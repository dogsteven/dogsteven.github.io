---
title: "[Graphene's Journal] Part 5.1: Executing a Workflow"
description: "The in-memory execution core: advancing the main orchestration, handling notifications, and producing execution events."
date: 2026-12-16
tags:
  - Graphene
draft: true
---

In [Part 4.5](/blog/software-engineering/graphene/part-4-5), I revisited the consistency requirements for executing a workflow instance concurrently. The resulting model has two distinct execution paths: advancing the main orchestration and handling notifications. Each path has different requirements for producing compatible execution histories.

This part moves from that execution model to its implementation in Graphene's in-memory execution core.

The implementation centers around `WorkflowExecutionContext`. It coordinates the workflow driver, which advances the workflow and handles signals, and the execution environment, which provides services for performing external operations.

I will focus on the execution protocol and the decisions behind it. The implementation is available in the [Graphene repository](https://github.com/dogsteven/Graphene/tree/feature/core-execution).

## The Execution Context

A `WorkflowExecutionContext` represents the in-memory state of a running workflow instance. It coordinates the interaction between three components:

- `WorkflowExecutionContext` manages the execution state and coordinates execution operations.
- `IWorkflowDriver` drives the workflow's main orchestration and exposes operations for handling signals, evaluating wait conditions, and retrieving the workflow result.
- `IExecutionEnvironment` provides the external services required by execution, including action invocation and wait-timeout registration.

The workflow driver and execution environment have different responsibilities. The driver determines what the workflow wants to execute, while the environment performs the operations requested by the workflow.

The interaction follows a command/outcome model. The execution context asks the driver to advance the orchestration. The driver returns a command, and the context executes it through the environment when necessary. The resulting outcome is then passed back to the driver on the next advancement.

The driver's interface reflects these two interaction paths:

```csharp
public interface IWorkflowDriver
{
    Task<WorkflowDriverAdvancement> Advance(byte[] outcome, bool isSuccessful);

    Task InvokeSignalHandler(string channel, byte[] payload);

    Task<bool> EvaluateWaitCondition();
}
```

`Advance` resumes the main orchestration using the previous command's outcome. Signal handlers and wait-condition evaluation operate on the workflow state independently of that advancement.

The execution context maintains the state required for this interaction: the current command, the previous outcome and its success status, the current progression, the waiting and terminal states, and the execution events produced by its operations.

With this state, the execution context implements two operations: `Advance` and `HandleNotifications`.

## Advancing the Main Orchestration

The `Advance` operation drives the main orchestration forward. It repeatedly asks the workflow driver for the next command and executes the returned command until reaching an execution boundary.

The driver can return one of three statuses:

- `Progressed`: the workflow submitted another command.
- `Completed`: the workflow completed successfully.
- `Failed`: the workflow failed unexpectedly.

When the driver reports `Progressed`, the execution context receives the submitted command and executes it.

### Action Invocation

An action command contains an action name, a payload, and a `ShouldPropagateFailure` flag.

The execution context invokes the action through `IExecutionEnvironment.InvokeAction`, passing the action name and payload. The environment returns an `ActionInvocationResult`, containing the outcome payload and whether the invocation succeeded.

The essential part of the action execution path is:

```csharp
var result = await _environment.InvokeAction(
    invokeAction.ActionName,
    invokeAction.Payload,
    _shutdownTokenSource.Token);

CompleteCurrentCommand(result.Payload, result.IsSuccessful);

_pendingExecutionEvents.Add(new ActionInvokedExecutionEvent
{
    ActionName = invokeAction.ActionName,
    Outcome = result.Payload,
    IsSuccessful = result.IsSuccessful,
    Checksum = Crc32.HashToUInt32(invokeAction.Payload)
});
```

`CompleteCurrentCommand` stores the outcome for the next driver advancement, clears the current command, and increments the progression.

The `ShouldPropagateFailure` flag determines how an unsuccessful action invocation affects the workflow.

When `ShouldPropagateFailure` is enabled, the execution context returns the unsuccessful outcome to the workflow driver. The workflow can then handle the failure as part of its orchestration.

When `ShouldPropagateFailure` is disabled, an unsuccessful invocation terminates the execution with the returned failure payload.

This gives the workflow author control over whether an action failure should be handled by the orchestration or terminate the execution.

### Bounding Advancement

An advancement operation needs a stable execution boundary. As discussed in Part 4.5, bounding advancement by elapsed time would allow concurrent attempts to stop at different commands due to differences in execution speed and scheduling conditions.

Graphene instead bounds advancement by the number of commands executed.

The `Advance` method accepts a `maxCount` argument, which defaults to one. Its main loop is:

```csharp
while (count < maxCount)
{
    var advancement = await AdvanceSingle();

    if (advancement != ExecutionAdvancement.Progressible)
    {
        return advancement;
    }

    ++count;
}

return ExecutionAdvancement.Progressible;
```

`AdvanceSingle` executes one command or reports that the workflow has reached a different execution state. The loop continues only when the command has completed and the workflow can make further progress.

An advancement operation therefore stops when:

- The maximum number of commands has been executed.
- The workflow enters a wait.
- The workflow completes.
- The workflow fails.

This gives the advancement operation a command-count boundary independent of execution speed.

For a given starting execution history, concurrent attempts of the same logical advancement task therefore execute the same bounded sequence of commands, subject to the consistency guarantee required from the execution environment for each action invocation.

The default of one command also allows the host to schedule advancement in smaller units. The core does not require every advancement operation to execute until the workflow reaches a wait.

## Waiting

A wait command represents a point where the workflow cannot proceed until its condition becomes satisfied or its timeout is handled.

When the driver submits a wait command, the execution context evaluates its condition through `IWorkflowDriver.EvaluateWaitCondition`.

There are two possible outcomes.

If the condition is already satisfied, the context completes the wait command immediately with a successful `true` outcome. The workflow can continue advancing.

If the condition is not satisfied, the context enters the waiting state. When the command has a timeout, the context first registers it through `IExecutionEnvironment.RegisterWaitTimeout`.

The transition can be expressed as:

```csharp
if (!await _driver.EvaluateWaitCondition())
{
    if (wait.TimeoutInSeconds.HasValue)
    {
        await _environment.RegisterWaitTimeout(
            InstanceId,
            _progression,
            wait.TimeoutInSeconds.Value,
            _shutdownTokenSource.Token);
    }

    IsWaiting = true;
}
else
{
    CompleteCurrentCommand(_valueSerializer.Serialize(true), true);
}
```

The timeout registration is associated with the instance and current progression. The progression identifies the logical command associated with the timeout registration, allowing a later timeout notification to be matched against the wait that is currently active.

The context then records the wait execution and returns `ExecutionAdvancement.Waiting` when it has entered the waiting state.

The execution environment owns timeout registration. The execution core only specifies the identity and timeout duration required for that registration; it does not prescribe how the environment retains or schedules timeout information.

## Handling Notifications

The second execution operation is `HandleNotifications`. It processes notifications delivered to the workflow instance, including external signals and wait-timeout notifications.

Unlike orchestration advancement, notification handling does not invoke external actions. It updates the workflow driver's state and produces execution events describing the notifications that were handled.

Notifications are processed in the order supplied to the execution context.

### Signal Notifications

When the context receives a signal notification, it invokes the corresponding signal handler through `IWorkflowDriver.InvokeSignalHandler`.

After the handler returns, the context evaluates the current wait condition if the workflow is waiting:

```csharp
await _driver.InvokeSignalHandler(signal.Channel, signal.Payload);

if (IsWaiting && await _driver.EvaluateWaitCondition())
{
    CompleteCurrentCommand(_valueSerializer.Serialize(true), true);

    IsWaiting = false;
}
```

If the condition becomes satisfied, the context completes the wait command with a successful `true` outcome and leaves the waiting state. The workflow can then continue from that outcome during a subsequent advancement operation.

Signal handling is independent of whether the workflow is currently waiting. A signal handler can update workflow state even when no wait command is active.

The context records a `SignalHandledExecutionEvent` after processing the signal.

### Wait-Timeout Notifications

A wait-timeout notification carries the progression of the wait command for which the timeout was registered.

The context only completes the current wait when it is waiting and the notification progression matches the current progression:

```csharp
if (IsWaiting && _progression == waitTimeout.Progression)
{
    CompleteCurrentCommand(
        _valueSerializer.Serialize(false),
        true);

    IsWaiting = false;
}
```

A matching timeout completes the wait command with a successful `false` outcome and leaves the waiting state.

A timeout notification belonging to an earlier progression does not complete the current wait. The context still records the handled timeout notification, preserving the notification's position in the execution history.

This progression check prevents a timeout notification from completing a different wait command.

### Notification Processing and Consistency

The execution context processes notifications sequentially. Each notification is handled before the next one begins.

This preserves the ordering of the notification sequence and produces a corresponding sequence of execution events.

As established in Part 4.5, notification handling has different consistency requirements from orchestration advancement. Processing notifications is side-effect-free before commit, so concurrent attempts may process different numbers of notifications while retaining compatible results.

For example, one attempt may process a notification prefix while another processes a longer prefix. If the longer attempt does not commit, its additional processing can be discarded without leaving external side effects behind.

The execution core therefore does not need to impose the same stable command-count boundary on notification handling.

## Producing Execution Events

Execution operations produce events that describe the resulting changes to the workflow instance.

For example:

- An action invocation produces an `ActionInvokedExecutionEvent`, containing the action name, outcome, success status, and checksum of the action payload.
- A wait command produces a `WaitExecutedExecutionEvent`, recording whether the workflow actually entered the waiting state and the requested timeout.
- Handling a signal produces a `SignalHandledExecutionEvent`.
- Handling a timeout produces a `WaitTimeoutHandledExecutionEvent`.
- Workflow completion and failure produce their corresponding terminal events.

The execution context accumulates these events in `PendingExecutionEvents`. The host can retrieve the events and persist them as part of the instance's execution history.

The context does not commit its pending events. Its responsibility ends at producing the execution result and the events describing that result. Persistence and commit remain responsibilities of the host.

This separation allows the in-memory execution core to operate independently of the storage and scheduling mechanisms used by the host.

## Closing

The execution core implements the two execution paths established in Part 4.5.

`Advance` drives the main orchestration through a bounded sequence of commands. Its external action invocations rely on the consistency guarantee required from the execution environment.

`HandleNotifications` processes external signals and timeout notifications in order. Its processing is side-effect-free before commit, allowing different execution attempts to process compatible notification prefixes.

These operations assume that the workflow driver and execution context already represent the correct state of the workflow instance. The next part examines how Graphene reconstructs that state from execution history.
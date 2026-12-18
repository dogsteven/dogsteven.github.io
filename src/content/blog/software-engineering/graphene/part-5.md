---
title: "[Graphene's Journal] Part 5: Implementing the In-Memory Execution Model"
description: "The implementation of Graphene's in-memory execution model, covering orchestration advancement, notification handling, replay, and shutdown."
date: 2026-12-18
tags:
  - Graphene
draft: false
---

In [Part 4](/blog/software-engineering/graphene/part-4), I designed the execution model for Graphene workflow instances. It defines two operations: advancing the main orchestration and handling notifications. I also introduced Execution History as the authoritative record of an instance's progress.

[Part 4.5](/blog/software-engineering/graphene/part-4-5) revisited the consistency requirements for these operations. Orchestration advancement must have a stable execution boundary, while notification handling must preserve the ordering of notifications.

With these decisions in place, I started implementing the in-memory execution model. The complete implementation is available in the [reference/execution-core branch](https://github.com/dogsteven/Graphene/tree/reference/execution-core).

## Advancing the Main Orchestration

The execution context advances the main orchestration through `IWorkflowDriver`. Each advancement supplies the outcome of the previous command and receives the next command.

```csharp
public interface IWorkflowDriver
{
    Task<WorkflowDriverAdvancement> Advance(byte[] outcome);

    // Other operations...
}
```

The driver interface requires the execution context to retain the outcome of the previously completed command. The first advancement uses an initial outcome; each subsequent advancement uses the outcome produced by the preceding command.

A simplified advancement loop looks like this:

```csharp
byte[] previousOutcome = initialOutcome;

while (true)
{
    var advancement = await driver.Advance(previousOutcome);

    if (advancement.Status != AdvancementStatus.Progressed)
        break;

    var command = advancement.Command;
    var result = await ExecuteCommand(command);

    if (!result.IsSuccessful)
        break;

    previousOutcome = result.Payload;
}
```

The execution context maintains this state in `_previousOutcome`. When a command completes, its outcome becomes the input to the next driver advancement.

## Retaining the Current Command

Some commands cannot complete during the advancement attempt in which they are obtained.

An action invocation may exhaust the retry attempts provided by the execution environment. A wait command may enter a waiting state and remain incomplete until a notification arrives. Registering a wait timeout may also exhaust its retry attempts.

The execution context must retain the command across advancement attempts. Otherwise, after an incomplete command, the next attempt would ask the driver for another command without having an outcome for the current one.

I introduced `_currentCommand` to retain the command being processed:

```csharp
private IDriverCommand? _currentCommand;
```

The driver is advanced only when `_currentCommand` is null. If a command remains incomplete, the next advancement attempt continues processing that command.

When a command completes, the execution context updates its previous outcome, clears the current command, and increments its progression:

```csharp
private void CompleteCurrentCommand(byte[] outcome)
{
    _previousOutcome = outcome;
    _currentCommand = null;
    ++_progression;
}
```

The progression counter is used to associate wait timeout notifications with the wait that registered them.

## Matching Wait Timeout Notifications

A wait timeout notification can arrive after its corresponding wait has already completed. Since notifications are buffered, an outdated timeout may be processed while the workflow is waiting at a subsequent wait point.

Checking only `IsWaiting` would allow that notification to complete the wrong wait.

The execution context associates each timeout registration with its current progression:

```csharp
await _environment.RegisterWaitTimeout(
    InstanceId,
    _progression,
    timeoutInSeconds,
    shutdownToken);
```

The timeout notification carries the progression supplied during registration:

```csharp
public sealed class WaitTimeoutNotification : INotification
{
    public int Progression { get; set; }
}
```

When handling the notification, the execution context checks whether the instance is waiting at the same progression:

```csharp
if (IsWaiting && _progression == waitTimeout.Progression)
{
    CompleteCurrentCommand(Serialize(false));
    IsWaiting = false;
}
```

A timeout notification from an earlier wait is therefore ignored when the execution context has progressed to another wait point.

The handled notification is still recorded in Execution History, including its progression. Replay uses this information to reconstruct the same state transition.

## Handling Transient Failures

The execution environment is responsible for retrying action invocations and wait timeout registrations. An unsuccessful action invocation or a `false` result from `RegisterWaitTimeout` means the environment has exhausted its retry attempts for that request.

The execution context reports this condition as a transient failure and stops advancing the instance:

```csharp
public enum ExecutionAdvancementStatus
{
    Progressible,
    Waiting,
    Completed,
    Failed,
    TransientlyFailed
}
```

The current command remains retained, and the previous outcome remains unchanged. The execution context does not request another command from the driver.

The outer layer suspends the advancement task for this instance. In a messaging-based implementation, this suspension is represented by dead-lettering the task.

An administrator can inspect the failure and resume the suspended execution. The advancement task then continues from the last committed execution history and retries the unfinished command. Once the transient failure is resolved, advancement can proceed to its stable boundary.

This keeps retry exhaustion and execution suspension outside the workflow programming model. Workflow authors can write orchestration code without implementing infrastructure-level retry, suspension, or resumption logic.

## Reconstructing the In-Memory State Through Replay

The execution context accumulates state as it advances the orchestration and handles notifications. After a worker failure, this state must be reconstructed from Execution History.

Replay also provides an opportunity to detect execution drift: the workflow may produce commands or state transitions that differ from those represented by the recorded history.

The main design consideration was selecting the events needed to reconstruct the execution context and validate its progression.

### Execution Events

The implementation records the following events:

| Event | Recorded information |
|---|---|
| `ActionInvokedExecutionEvent` | Action name, outcome, and payload checksum |
| `WaitExecutedExecutionEvent` | Whether the execution entered the waiting state and the timeout |
| `SignalHandledExecutionEvent` | Signal channel and payload |
| `WaitTimeoutHandledExecutionEvent` | Progression of the timeout notification |
| `ExecutionCompletedExecutionEvent` | Successful termination |
| `ExecutionFailedExecutionEvent` | Failure information |

An action invocation records its outcome because subsequent workflow progression depends on that value. The action name and payload checksum provide information for validating the command produced during replay.

A wait event records whether the execution entered the waiting state and the timeout associated with the command. These values allow replay to validate the wait command and the evaluated condition.

Signal events preserve the channel and payload passed to the workflow's signal handler. Timeout events preserve the progression associated with the notification, maintaining its relationship with the originating wait.

Terminal events record whether the workflow completed or failed. The failure event also retains the failure message.

Together, these events preserve the information needed to reconstruct the execution context.

### Detecting Execution Drift

During replay, the driver executes the workflow from its initial state. The execution context supplies recorded command outcomes and replays handled notifications. It then compares the driver's behavior against the recorded events.

The implementation performs several checks:

- The next command must have the expected type.
- An action command must have the recorded action name.
- Its payload checksum must match the recorded checksum.
- A wait command must have the recorded timeout.
- The evaluated wait condition must agree with whether the execution originally entered the waiting state.
- The driver must report the expected completion or failure state.

For action commands, the implementation records a CRC32 checksum of the command payload:

```csharp
new ActionInvokedExecutionEvent
{
    ActionName = actionName,
    Outcome = result.Payload,
    Checksum = Crc32.HashToUInt32(invokeAction.Payload)
};
```

Replay calculates the checksum from the command produced by the driver and compares it with the recorded value. A mismatch indicates that the workflow produced a different action payload at the corresponding point in its execution.

When a check fails, the execution context throws `ExecutionDriftException`, which identifies the instance and progression where the mismatch occurred. The context is then invalidated.

These checks are intentionally limited to information that can be compared efficiently during replay. The current implementation uses command type, action name, CRC32 payload checksum, wait configuration, wait-condition evaluation, and terminal status to detect meaningful divergence without requiring a complete comparison of the workflow's internal state.

## Shutting Down the Execution Context

The execution context must also coordinate shutdown with ongoing operations.

The driver interface requires that at most one driver method execute at a time and that the driver cannot be accessed after shutdown. The execution context enforces serialized access through `SemaphoreSlim`:

```csharp
private readonly SemaphoreSlim _semaphore;
```

Driver operations acquire the semaphore before accessing the driver and check whether the execution context is still active. Notification handling uses the same synchronization mechanism.

Shutdown acquires the semaphore before marking the context inactive. This allows an operation already holding the semaphore to finish while preventing subsequent operations from accessing the driver.

Environment operations also need to cooperate with shutdown. Action invocation and timeout registration receive a cancellation token from the execution context:

```csharp
private readonly CancellationTokenSource _shutdownTokenSource;
```

The shutdown process marks the context inactive under the semaphore, signals cancellation to environment operations, and then shuts down the driver.

```csharp
public async Task Shutdown()
{
    await _semaphore.WaitAsync();

    try
    {
        if (!_isActive)
            return;

        _isActive = false;
    }
    finally
    {
        _semaphore.Release();
    }

    await _shutdownTokenSource.CancelAsync();
    await _driver.Shutdown();
}
```

This provides serialized driver access, prevents new driver operations after shutdown begins, and gives ongoing environment operations an opportunity to stop cooperatively.

## Reconsidering Failure Propagation

I initially introduced `ShouldPropagateFailure` to let workflow authors handle transient failures themselves, without depending on Graphene's dead-letter mechanism.

This decision introduced a problem for replay. Executions starting from the same execution history can observe different sequences of transient failures. Since workflow authors could handle these failures in their orchestration code, those differences could lead to different control-flow paths. The resulting sequence of interactions with the driver would then diverge from the sequence represented by the execution history.

I removed `ShouldPropagateFailure` and moved dead-letter handling directly into Graphene. Transient failures now cause Graphene to suspend the instance through its dead-letter mechanism, rather than exposing them as conditions for workflow authors to handle.

A dead-lettered instance does not handle notifications. This prevents notification handling from changing the instance's execution state while its advancement is suspended.

This was a mistake in the original design. Allowing workflow authors to handle transient failures introduced nondeterminism into the orchestration's observable execution path, making reconstruction from execution history unreliable.

## Closing

The in-memory execution model is implemented around three components:

- `WorkflowExecutionContext` maintains execution state and coordinates orchestration advancement, notification handling, replay, and shutdown.
- `IWorkflowDriver` provides access to the workflow coroutine.
- `IExecutionEnvironment` provides action invocation and wait timeout registration.

The execution context exposes pending execution events to the outer layer. Persistence, task scheduling, and committing execution history remain responsibilities of that layer.

The complete implementation is available in the [reference/execution-core branch](https://github.com/dogsteven/Graphene/tree/reference/execution-core).

With the in-memory execution model in place, the next stage is integrating it with the infrastructure responsible for durable execution across workers and process failures.

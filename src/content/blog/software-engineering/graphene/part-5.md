---
title: "[Graphene's Journal] Part 5: Implementing the In-Memory Execution Core"
description: "Implementing the in-memory execution model."
date: 2026-12-19
tags:
  - Graphene
draft: false
---

In [Part 4](/blog/software-engineering/graphene/part-4), I established the execution model for Graphene. A Workflow Instance has two independent execution paths: advancing the main orchestration and handling notifications. Its Execution History is the authoritative record of execution, while the Notification Inbox buffers asynchronously delivered notifications.

In [Part 4.5](/blog/software-engineering/graphene/part-4.5), I revisited the consistency requirements behind this model. The original trace-stability argument was insufficient, because compatible execution-history prefixes do not guarantee consistency between committed histories and external side effects. The revised design gives the two paths different guarantees:

- An orchestration advancement must reach a stable execution boundary. Executing the same advancement task from the same starting execution history must produce the same resulting execution history.
- Notification handling is side-effect-free before commit, and its results preserve notification ordering. Different execution attempts may therefore process different numbers of notifications and still remain compatible.

This part implements the in-memory execution core, which holds the state of a Workflow Instance while it advances, handles notifications, and produces execution events. I won't cover notification handling itself, because it is straightforward. The code shown demonstrates the decisions rather than being final.

## Advancing the Main Orchestration

### Transient Failures

Graphene lets action authors define actions and handle their transient failures. They know best whether to retry, back off, or recover some other way. When their strategy doesn't work, the action reports the transient failure back to Graphene, which dead-letters the instance so that a human operator can handle it manually.

This interacts with the stable boundary. Every advancement task must continue until it reaches a true wait or performs the configured maximum number of advancements. If a transient failure stops a task halfway, the outer layer has to dead-letter the instance and also persist enough information that, when an operator resumes it, execution continues to the stable boundary of the ongoing task.

So the advancement result reports the number of successful advancements:

```csharp
public readonly struct ExecutionAdvancement
{
    public readonly ExecutionAdvancementStatus Status;

    public readonly int NumberOfSuccessAdvancements;

    public readonly byte[]? TransientFailure;
}
```

For example, with a limit of ten advancements and a failure after four, the outer layer persists "four done" along with the dead-letter record. On resumption, six advancements remain, and the task reaches the same boundary it would have reached without the failure.

The execution context derives the count from the execution events produced during the current call:

```csharp
var baseline = _pendingExecutionEvents.Count;
var numberOfSuccessAdvancements = 0;

while (numberOfSuccessAdvancements < maximumNumberOfAdvancements)
{
    var (status, transientFailure) = await AdvanceOne();

    numberOfSuccessAdvancements = _pendingExecutionEvents.Count - baseline;

    // Handle the advancement status.
}
```

### Retaining State Between Driver Advancements

The driver's `Advance` takes the outcome of the previous command and returns the next command, so the execution context must retain that outcome between calls.

There is also an intermediate state: the context may have fetched a command from the driver without having completed it, as when an action invocation hits a transient failure. The next advancement must then retry that command rather than call `Advance` again, so the context retains the current command too:

```csharp
private byte[] _previousOutcome;

private IDriverCommand? _currentCommand;
```

The driver is asked for a command only when none is outstanding:

```csharp
if (_currentCommand == null)
{
    var advancement = await SerializeDriverAccess(() => _driver.Advance(_previousOutcome));

    switch (advancement.Status)
    {
        case WorkflowDriverAdvancement.AdvancementStatus.Progressed:
            _currentCommand = advancement.Command;
            break;

        // Handle completion and failure.
    }
}
```

A transient failure leaves `_currentCommand` untouched:

```csharp
var result = await _environment.InvokeAction(
    actionName,
    payload,
    _shutdownTokenSource.Token);

if (!result.IsSuccessful)
{
    return (ExecutionAdvancementStatus.TransientlyFailed, result.Payload);
}

CompleteCurrentCommand(result.Payload);
```

Only a success stores the outcome and clears the command:

```csharp
private void CompleteCurrentCommand(byte[] outcome)
{
    _previousOutcome = outcome;
    _currentCommand = null;
    ++_progression;
}
```

## Matching Wait Timeouts

A wait can register a timeout, and the timeout notification is delivered asynchronously. One problem follows: a notification from an old wait can arrive and be handled while a newer wait is active. For example, an instance registers a timeout, completes the wait through an external signal, and advances to another wait. The old notification then arrives and would complete the new wait. The instance identifier cannot tell the two apart, since both belong to the same instance.

The two waits need to be matched with their own notifications, which is why I introduce **progression**. It increments whenever the current command completes, as `CompleteCurrentCommand` above shows. A timeout registration carries the progression of its wait:

```csharp
await _environment.RegisterWaitTimeout(
    InstanceId,
    _progression,
    timeoutInSeconds,
    _shutdownTokenSource.Token);
```

The timeout notification carries it back, and the handler completes the wait only if it matches:

```csharp
case WaitTimeoutNotification waitTimeout:
    if (_isWaiting && _progression == waitTimeout.Progression)
    {
        CompleteCurrentCommand(_valueSerializer.Serialize(false));
        _isWaiting = false;
    }

    break;
```

An old notification is still delivered and handled, but its progression no longer matches, so it does nothing.

## Recording Execution Events

The Execution History has to hold enough information to replay and to detect drift. Replay must be fast, and detection must be accurate enough, though not absolutely accurate. That is why I don't record every byte of every input.

### Notification Events

Notification handlers are deterministic, so the execution event can replicate the notification itself, and replay invokes the same handler with it. The events are designed around that:

```csharp
public sealed class SignalHandledExecutionEvent : IExecutionEvent
{
    public string Channel { get; set; } = null!;

    public byte[] Payload { get; set; } = null!;
}

public sealed class WaitTimeoutHandledExecutionEvent : IExecutionEvent
{
    public int Progression { get; set; }
}
```

They are recorded after the notification is handled:

```csharp
_pendingExecutionEvents.Add(new SignalHandledExecutionEvent
{
    Channel = signal.Channel,
    Payload = signal.Payload
});
```

### Command Events

For commands, I record both the command and its outcome. For an action invocation, the command is the action name plus a payload, and I record a CRC32 checksum of the payload instead of the payload itself. It is cheap to compute, it is enough to notice that replay issues a different invocation than the recorded one, and its collision risk is acceptable for drift detection.

```csharp
public sealed class ActionInvokedExecutionEvent : IExecutionEvent
{
    public string ActionName { get; set; } = null!;

    public byte[] Outcome { get; set; } = null!;

    public uint Checksum { get; set; }
}
```

The event is recorded only after the invocation succeeds:

```csharp
_pendingExecutionEvents.Add(new ActionInvokedExecutionEvent
{
    ActionName = actionName,
    Outcome = result.Payload,
    Checksum = Crc32.HashToUInt32(invokeAction.Payload)
});
```

A wait records its timeout configuration and whether the context actually entered the waiting state:

```csharp
public sealed class WaitExecutedExecutionEvent : IExecutionEvent
{
    public bool DidWait { get; set; }

    public double? TimeoutInSeconds { get; set; }
}
```

The replay logic is straightforward, so I won't go through it.

## Shutting Down an Execution Context

Shutdown needs more than serialized access to the driver. Once it is called, nothing may touch the driver except `Shutdown` itself. The context therefore has an active flag, and shutdown sets it to false as soon as it holds the semaphore. Every driver access checks the flag inside the same critical section, which is why the code is structured this way:

```csharp
private async Task<TValue> SerializeDriverAccess<TValue>(
    Func<Task<TValue>> transaction)
{
    try
    {
        await _semaphore.WaitAsync();

        if (!_isActive)
        {
            throw new ExecutionShutdownException();
        }

        return await transaction();
    }
    finally
    {
        _semaphore.Release();
    }
}
```

```csharp
public async Task Shutdown()
{
    try
    {
        await _semaphore.WaitAsync();

        if (!_isActive)
        {
            return;
        }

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

Any driver operation already running finishes before `_isActive` becomes false, and every later operation fails the check, so the driver can then be shut down safely.

Replaying an execution event is fast, and so is handling a notification. For both, the whole operation is the critical section.

The advancement path needs more care, because between driver interactions it calls the environment to invoke actions and register timeouts. Those calls have side effects and can take far longer than a driver operation. Holding the semaphore across them would make shutdown wait for an action to finish, so advancement takes the semaphore only around individual driver interactions, as `SerializeDriverAccess(() => _driver.Advance(...))` shows.

As a consequence, shutdown does not wait for in-flight environment requests, so they must be told to stop another way. Every environment request receives a shared shutdown token, and shutdown cancels it right after marking the context inactive, asking the environment to stop cooperatively:

```csharp
result = await _environment.InvokeAction(
    actionName,
    payload,
    _shutdownTokenSource.Token);
```

A cancellation caused by this token is translated into `ExecutionShutdownException`, so the advancement path stops as a shutdown rather than a failure:

```csharp
catch (OperationCanceledException exception)
    when (exception.CancellationToken == _shutdownTokenSource.Token)
{
    throw new ExecutionShutdownException();
}
```

## A Decision I Eventually Dropped

At first, I didn't want users of the library to use Graphene's dead-letter system. It is a dependency, and therefore a risk. So I added a `ShouldPropagateFailure` property to the action command definition, letting workflow authors handle transient failures inside the workflow or route them to their own dead-letter systems.

After thinking it through, I found that this breaks the consistency requirement, because it creates divergence. One worker may receive a transient failure and the workflow handles it, while another worker executes the same action successfully. Their progressions differ, producing incompatible execution histories from the same starting history.

So I dropped the property. Every transient failure that the action author's policy cannot handle now goes to Graphene's dead-letter system, and users of the library must accept that dependency and its risk as the trade-off for consistency.

## Closing

The in-memory execution core can now advance a workflow across successive driver interactions and resume an unfinished advancement task after a transient failure. It matches wait timeouts to their waits through progression, produces the execution events needed for replay and drift detection, and shuts down with a clear boundary around driver access.

We have now walked through all the technical decisions behind the in-memory execution core; the remaining work is largely implementation work, and the complete code is available in the [`feature/execution-core` branch](https://github.com/dogsteven/Graphene/tree/feature/execution-core?utm_source=chatgpt.com).

This is the in-memory foundation of a Workflow Instance. The surrounding layers can now build on it to advance and recover instances.
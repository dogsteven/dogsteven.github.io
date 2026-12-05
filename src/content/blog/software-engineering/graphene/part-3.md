---
title: "[Graphene's Journal] Part 3: Adapting Async Workflows to Coroutines"
description: "Adapting ordinary C# async workflows to an externally driven coroutine interface using rendezvous channels."
date: 2026-12-04
tags:
  - Graphene
draft: false
---

In [Part 2](/blog/software-engineering/graphene/part-2), I introduced asymmetric coroutines as the execution model for imperative workflows. The model has two participants with complementary responsibilities:

- The workflow sends a command and waits for its outcome.
- The execution engine waits for a command, executes it, and sends back its outcome.

I want to implement this interaction model using ordinary C# async methods. This requires a way for the workflow and the execution engine to communicate and synchronize their execution.

## Stateful Transition Systems

I use the following interface to represent a stateful object-oriented transition system:

```csharp
public interface ITransitionSystem<TInput, TOutput>
{
    public TOutput Handle(TInput input);
}
```

The object's internal state is encapsulated by its implementation. Each invocation of `Handle` applies an input to the current state and produces an output.

A workflow coroutine can be represented using the same interface:

```csharp
public interface IWorkflowCoroutine<TCommand, TOutcome>
{
    public Task<WorkflowCoroutineAdvance<TCommand>> AdvanceAsync(TOutcome outcome);

    public Task RequestShutdownAsync();
}
```

`AdvanceAsync` supplies the outcome of a previously issued command and advances the coroutine. An advancement can produce a command, indicate normal completion, or report a failure.

## Representing an Async Workflow

The asymmetric coroutine model defines how the workflow and execution engine interact. I want workflow authors to express this interaction through ordinary imperative C# code.

The workflow needs to submit commands and wait for their outcomes, while the execution engine remains responsible for receiving and executing those commands. To support this, I introduce a context object as the boundary between the workflow and the execution engine.

The workflow receives an `IAsyncWorkflowContext<TCommand, TOutcome>` and uses it to submit commands:

```csharp
public interface IAsyncWorkflowContext<in TCommand, TOutcome>
{
    public Task<TOutcome> ExecuteAsync(TCommand command);
}

public interface IAsyncWorkflow<out TCommand, TOutcome>
{
    public Task ExecuteAsync(IAsyncWorkflowContext<TCommand, TOutcome> context);
}
```

`ExecuteAsync` submits a command and waits for its outcome. This gives the workflow author an imperative programming model while allowing Graphene to take control of command execution and workflow progression.

The payment workflow from Part 2 can be expressed using this interface:

```csharp
public sealed class PaymentWorkflow : AsyncWorkflowBase<PaymentCommand, PaymentOutcome>
{
    private readonly OrderInfo _orderInfo;
    private readonly TimeSpan _gatewayTimeout;
    private string? _paymentStatus;

    public PaymentWorkflow(OrderInfo orderInfo, TimeSpan gatewayTimeout) : base()
    {
        _orderInfo = orderInfo;
        _gatewayTimeout = gatewayTimeout;
        _paymentStatus = "pending";
    }

    public async Task ExecuteAsync(IAsyncWorkflowContext<PaymentCommand, PaymentOutcome> context)
    {
        var createPaymentOutcome = await context.ExecuteAsync(new CreatePayment(_orderInfo.OrderId, _orderInfo.Total, _orderInfo.Currency));
        var paymentInfo = createPaymentOutcome.PaymentInfo;

        RegisterExternalSignal("payment", (PaymentStatusSignal signal) =>
        {
            _paymentStatus = signal.Status;
        });

        await context.ExecuteAsync(new SendPaymentEmail(_orderInfo.CustomerId, paymentInfo.PaymentLink));

        var waitOutcome = await Wait(context, () => _paymentStatus != "pending", _gatewayTimeout);

        if (waitOutcome.TimedOut)
        {
            var statusOutcome = await context.ExecuteAsync(new GetPaymentStatus(paymentInfo.Reference));
            paymentStatus = statusOutcome.Status;
        }

        if (paymentStatus == "success")
        {
            await context.ExecuteAsync(new NotifyPaymentSuccess(_orderInfo.OrderId));
        }
        else
        {
            await context.ExecuteAsync(new NotifyPaymentFailure(_orderInfo.OrderId));
        }
    }
}
```

## Rendezvous Channels

The interaction between the workflow and the execution engine requires synchronization at each command exchange. When the workflow submits a command, the execution engine must receive it before the workflow proceeds. Similarly, the workflow must wait until the execution engine provides the corresponding outcome.

I use synchronous handoff for both exchanges. A rendezvous channel provides this behavior: a sender waits until a receiver accepts its value, and a receiver waits until a sender provides one.

```csharp
public interface IRendezvousChannel<TValue>
{
    public Task<RendezvousChannelReceiveResult<TValue>> ReceiveAsync();
    public Task<RendezvousChannelSendResult> SendAsync(TValue value);

    public void RequestShutdown();
}
```

A rendezvous channel transfers values directly between a sender and a receiver without buffering. A send operation completes when a receiver accepts the value; a receive operation completes when a sender provides one.

The channel supports at most one pending sender and one pending receiver. Registering another operation of the same kind while one is pending is invalid.

Shutdown releases pending senders and receivers. Subsequent operations observe the shutdown state.

The send and receive results distinguish a successful handoff from shutdown:

```csharp
public readonly struct RendezvousChannelReceiveResult<TValue>
{
    public readonly bool IsShutdownRequested;

    public readonly TValue Value;

    public RendezvousChannelReceiveResult(bool isShutdownRequested, TValue value)
    {
        IsShutdownRequested = isShutdownRequested;
        Value = value;
    }
}

public readonly struct RendezvousChannelSendResult
{
    public readonly bool IsShutdownRequested;

    private RendezvousChannelSendResult(bool isShutdownRequested)
    {
        IsShutdownRequested = isShutdownRequested;
    }

    public static readonly RendezvousChannelSendResult ShutdownRequestedTrue = new(true);

    public static readonly RendezvousChannelSendResult ShutdownRequestedFalse = new(false);
}
```

The channel implementation is independent of the workflow adapter. Its task-based implementation is included in Appendix A.

## Bridging Async Workflows and Workflow Coroutines

With the programming model and synchronization primitive in place, I can implement the adapter that connects `IAsyncWorkflow` to `IWorkflowCoroutine`.

The adapter uses two rendezvous channels:

```csharp
private readonly IRendezvousChannel<CommandMessage<TCommand>?> _commandMessageChannel;
private readonly IRendezvousChannel<TOutcome> _outcomeChannel;
```

`_commandMessageChannel` transfers commands and workflow termination notifications from the async workflow to the adapter. `_outcomeChannel` transfers command outcomes from the adapter to the async workflow.

These channels implement the two directions of communication in the asymmetric coroutine model. The workflow sends a command through `_commandMessageChannel` and waits for an outcome through `_outcomeChannel`. The adapter receives the command and later supplies its outcome.

### Command Messages

The command channel carries three possible results: a command, normal workflow completion, or workflow failure.

I use a nullable command message to represent these alternatives:

```csharp
public readonly struct CommandMessage<TCommand>
{
    public readonly bool IsSuccess;

    public readonly TCommand Command;

    public readonly Exception Failure;

    public CommandMessage(bool isSuccess, TCommand command, Exception failure)
    {
        IsSuccess = isSuccess;
        Command = command;
        Failure = failure;
    }
}
```

A non-null message with `IsSuccess` set to `true` represents a command. A non-null message with `IsSuccess` set to `false` represents a workflow failure. A null message represents normal completion.

### The Async Workflow Context

The async workflow context implements the workflow's side of the communication protocol.

When `ExecuteAsync` is invoked, the context sends a command message through `_commandMessageChannel` and waits for the corresponding outcome through `_outcomeChannel`. The rendezvous channels synchronize these operations with the adapter.

If either channel reports a shutdown request, the context throws `WorkflowShutdownException`. This exception unwinds the asynchronous workflow's call stack, allowing the workflow to terminate when the adapter shuts down. The adapter handles this exception separately from ordinary workflow failures.

```csharp
public sealed class WorkflowShutdownException : Exception {}

public sealed class ChannelBasedAsyncWorkflowContext<TCommand, TOutcome> : IAsyncWorkflowContext<TCommand, TOutcome>
{
    private readonly IRendezvousChannel<CommandMessage<TCommand>?> _commandMessageChannel;
    private readonly IRendezvousChannel<TOutcome> _outcomeChannel;

    public ChannelBasedAsyncWorkflowContext(IRendezvousChannel<CommandMessage<TCommand>?> commandMessageChannel, IRendezvousChannel<TOutcome> outcomeChannel)
    {
        _commandMessageChannel = commandMessageChannel;
        _outcomeChannel = outcomeChannel;
    }

    public async Task<TOutcome> ExecuteAsync(TCommand command)
    {
        var commandSendResult = await _commandMessageChannel.SendAsync(new CommandMessage<TCommand>(true, command, null!));

        if (commandSendResult.IsShutdownRequested)
        {
            throw new WorkflowShutdownException();
        }

        var outcomeReceiveResult = await _outcomeChannel.ReceiveAsync();

        if (outcomeReceiveResult.IsShutdownRequested)
        {
            throw new WorkflowShutdownException();
        }

        return outcomeReceiveResult.Value;
    }
}
```

### The Coroutine Adapter

The coroutine adapter implements the other side of the communication protocol. It runs the asynchronous workflow and exposes its progression through `IWorkflowCoroutine<TCommand, TOutcome>`.

The adapter starts the asynchronous workflow but does not immediately let it proceed. `StartWorkflowAsync` first waits for an outcome through `_outcomeChannel`. The first call to `AdvanceAsync` supplies this initial value and activates the workflow.

After activation, the workflow runs until it reaches an `ExecuteAsync` call. The context sends a command through `_commandMessageChannel` and waits for its outcome. Meanwhile, `AdvanceAsync` supplies that outcome through `_outcomeChannel` and receives the next command message.

The adapter translates the received message into a coroutine advancement:

- A successful command message produces `Progressed`.
- A failure message produces `Failed`.
- A null message produces `Completed`.

The implementation is:

```csharp
public sealed class WorkflowCoroutineAdapterForAsyncWorkflow<TCommand, TOutcome> : IWorkflowCoroutine<TCommand, TOutcome>
{
    private readonly IRendezvousChannel<CommandMessage<TCommand>?> _commandMessageChannel;
    private readonly IRendezvousChannel<TOutcome> _outcomeChannel;

    private readonly SemaphoreSlim _semaphore;

    private bool _isActive;

    public WorkflowCoroutineAdapterForAsyncWorkflow(IRendezvousChannelFactory channelFactory, IAsyncWorkflow<TCommand, TOutcome> asyncWorkflow)
    {
        _commandMessageChannel = channelFactory.Create<CommandMessage<TCommand>?>();
        _outcomeChannel = channelFactory.Create<TOutcome>();

        _semaphore = new SemaphoreSlim(1, 1);

        _isActive = true;

        _ = StartWorkflowAsync(asyncWorkflow);
    }

    private async Task StartWorkflowAsync(IAsyncWorkflow<TCommand, TOutcome> asyncWorkflow)
    {
        try
        {
            var context = new ChannelBasedAsyncWorkflowContext<TCommand, TOutcome>(_commandMessageChannel, _outcomeChannel);

            var firstActivationResult = await _outcomeChannel.ReceiveAsync();

            if (firstActivationResult.IsShutdownRequested)
            {
                return;
            }

            try
            {
                await asyncWorkflow.ExecuteAsync(context);
            }
            catch (WorkflowShutdownException)
            {
                return;
            }
            catch (Exception failure)
            {
                await _commandMessageChannel.SendAsync(new CommandMessage<TCommand>(false, default!, failure));
                return;
            }

            await _commandMessageChannel.SendAsync(null);
        }
        catch
        {
            return;
        }
    }

    public async Task<WorkflowCoroutineAdvance<TCommand>> AdvanceAsync(TOutcome outcome)
    {
        try
        {
            await _semaphore.WaitAsync();

            if (!_isActive)
            {
                throw new InvalidOperationException("The coroutine is already deactivated");
            }

            await _outcomeChannel.SendAsync(outcome);

            var commandMessage = (await _commandMessageChannel.ReceiveAsync()).Value;

            if (!commandMessage.HasValue)
            {
                _isActive = false;
                return new WorkflowCoroutineAdvance<TCommand>(WorkflowCoroutineAdvance<TCommand>.AdvanceFlag.Completed, default!, null!);
            }

            if (!commandMessage.Value.IsSuccess)
            {
                _isActive = false;
                var failure = commandMessage.Value.Failure;
                return new WorkflowCoroutineAdvance<TCommand>(WorkflowCoroutineAdvance<TCommand>.AdvanceFlag.Failed, default!, failure);
            }

            var command = commandMessage.Value.Command;
            return new WorkflowCoroutineAdvance<TCommand>(WorkflowCoroutineAdvance<TCommand>.AdvanceFlag.Progressed, command, null!);
        }
        finally
        {
            _semaphore.Release();
        }
    }

    public async Task RequestShutdownAsync()
    {
        try
        {
            await _semaphore.WaitAsync();

            if (!_isActive)
            {
                return;
            }

            _isActive = false;

            _commandMessageChannel.RequestShutdown();
            _outcomeChannel.RequestShutdown();
        }
        finally
        {
            _semaphore.Release();
        }
    }
}
```

Accesses to a workflow coroutine instance are expected to be serialized, which is guaranteed by the semaphore in this implementation. The semaphore may not be necessary in the actual implementation when serialization is already guaranteed by the caller.

### Limitation: Shutdown Exception Propagation

The adapter currently uses `WorkflowShutdownException` as a control-flow signal. When either rendezvous channel is shut down, `IAsyncWorkflowContext.ExecuteAsync` throws this exception. `StartWorkflowAsync` catches it outside the workflow's `ExecuteAsync` call and treats it as workflow termination.

This mechanism relies on the exception propagating through the workflow's call stack. However, `WorkflowShutdownException` derives from `Exception`, so ordinary exception handling in workflow code can intercept it. For example, a `catch (Exception)` surrounding a call to `context.ExecuteAsync` will also catch the shutdown signal. If the workflow swallows or replaces the exception, it may continue executing after shutdown has been requested, and the adapter can no longer rely on the exception to unwind the workflow.

Consequently, workflow authors must be aware of this infrastructure exception and ensure that their exception handling never consumes it. This imposes an artificial constraint on otherwise ordinary C# code: an exception used internally by the adapter becomes something that workflow authors must account for in their own error handling.

## What's Next

With the async workflow adapter in place, the next post will focus on designing the execution engine. I'll examine its responsibilities, its interaction with workflow coroutines, and how command execution fits into the overall execution model.

## Appendix A: Task-Based Rendezvous Channel

The following is a task-based implementation of the rendezvous channel.

```csharp
public interface IRendezvousChannel<TValue>
{
    public Task<RendezvousChannelReceiveResult<TValue>> ReceiveAsync();
    public Task<RendezvousChannelSendResult> SendAsync(TValue value);

    public void RequestShutdown();
}

public readonly struct RendezvousChannelReceiveResult<TValue>
{
    public readonly bool IsShutdownRequested;

    public readonly TValue Value;

    public RendezvousChannelReceiveResult(bool isShutdownRequested, TValue value)
    {
        IsShutdownRequested = isShutdownRequested;
        Value = value;
    }
}

public readonly struct RendezvousChannelSendResult
{
    public readonly bool IsShutdownRequested;

    private RendezvousChannelSendResult(bool isShutdownRequested)
    {
        IsShutdownRequested = isShutdownRequested;
    }

    public static RendezvousChannelSendResult ShutdownRequestedTrue = new(true);
    public static RendezvousChannelSendResult ShutdownRequestedFalse = new(false);
}

public sealed class TaskBasedRendezvousChannel<TValue> : IRendezvousChannel<TValue>
{
    private readonly Lock _lock;

    private bool _isActive;
    
    private TaskCompletionSource<RendezvousChannelReceiveResult<TValue>>? _receiver;
    
    private TaskCompletionSource<RendezvousChannelSendResult>? _sender;
    private TValue _pendingValue;

    public TaskBasedRendezvousChannel()
    {
        _lock = new Lock();

        _isActive = true;

        _receiver = null;

        _sender = null;
        _pendingValue = default!;
    }

    public async Task<RendezvousChannelReceiveResult<TValue>> ReceiveAsync()
    {
        TaskCompletionSource<RendezvousChannelReceiveResult<TValue>> receiver;
        
        lock (_lock)
        {
            if (!_isActive)
            {
                return new RendezvousChannelReceiveResult<TValue>(true, default!);
            }
            
            if (_receiver != null)
            {
                throw new InvalidOperationException("Multiple receivers is not supported");
            }

            if (_sender != null)
            {
                var pendingValue = _pendingValue;
                _pendingValue = default!;

                _sender.TrySetResult(RendezvousChannelSendResult.ShutdownRequestedFalse);
                _sender = null;

                return new RendezvousChannelReceiveResult<TValue>(false, pendingValue);
            }
            
            _receiver = new TaskCompletionSource<RendezvousChannelReceiveResult<TValue>>(TaskCreationOptions.RunContinuationsAsynchronously);
            receiver = _receiver;
        }

        return await receiver.Task.ConfigureAwait(false);
    }

    public async Task<RendezvousChannelSendResult> SendAsync(TValue value)
    {
        TaskCompletionSource<RendezvousChannelSendResult> sender;
        
        lock (_lock)
        {
            if (!_isActive)
            {
                return RendezvousChannelSendResult.ShutdownRequestedTrue;
            }
            
            if (_sender != null)
            {
                throw new InvalidOperationException("Multiple senders is not supported");
            }

            if (_receiver != null)
            {
                _receiver.TrySetResult(new RendezvousChannelReceiveResult<TValue>(false, value));
                _receiver = null;

                return RendezvousChannelSendResult.ShutdownRequestedFalse;
            }
            
            _sender = new TaskCompletionSource<RendezvousChannelSendResult>(TaskCreationOptions.RunContinuationsAsynchronously);
            _pendingValue = value;

            sender = _sender;
        }
        
        return await sender.Task.ConfigureAwait(false);
    }

    public void RequestShutdown()
    {
        TaskCompletionSource<RendezvousChannelReceiveResult<TValue>>? receiver;
        TaskCompletionSource<RendezvousChannelSendResult>? sender;
        
        lock (_lock)
        {
            if (!_isActive)
            {
                return;
            }

            _isActive = false;
            
            receiver = _receiver;
            sender = _sender;

            _receiver = null;
            _sender = null;
        }
        
        receiver?.TrySetResult(new RendezvousChannelReceiveResult<TValue>(true, default!));
        sender?.TrySetResult(RendezvousChannelSendResult.ShutdownRequestedTrue);
    }
}
```

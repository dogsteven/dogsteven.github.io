---
title: "[Graphene's Journal] Part 3: Adapting Async Workflows to Coroutines"
description: "Adapting ordinary C# async workflows to an externally driven coroutine interface using rendezvous channels."
date: 2026-12-04
tags:
  - Graphene
draft: false
---

## Implementing the Async Workflow Adapter

In Part 2, I introduced asymmetric coroutines as the execution model for imperative workflows. The execution engine drives the workflow by providing command outcomes and receiving subsequent commands.

This post describes how to implement this model in C# using asynchronous methods and rendezvous channels.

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

`AdvanceAsync` supplies the outcome of a previously issued command and returns the result of the next advancement. An advancement can produce a command, indicate normal completion, or report a failure.

## Representing an Async Workflow

The workflow programming model should preserve the imperative nature of orchestration code. Developers should be able to describe a process using ordinary C# control flow, without taking ownership of its execution.

This is why the workflow receives an `IAsyncWorkflowContext<TCommand, TOutcome>` rather than implementing command execution itself.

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

The context establishes the boundary between orchestration and execution. Workflow developers describe what the process should do and use the context whenever an operation needs to be executed. Graphene retains responsibility for executing those operations and controlling the workflow's progression.

The workflow author therefore retains the familiar imperative programming model, while the execution mechanism remains under Graphene's control.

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
        _paymentStatus = null;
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

The workflow remains imperative: its execution order, conditional branches, and asynchronous control flow are expressed directly in C#. The context provides the means to request execution without transferring execution ownership to the workflow implementation.

## Rendezvous Channels

The adapter uses rendezvous channels to synchronize the async workflow and the coroutine driver.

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

The adapter connects `IAsyncWorkflow` to `IWorkflowCoroutine` through two rendezvous channels:

```csharp
private readonly IRendezvousChannel<CommandMessage<TCommand>?> _commandMessageChannel;
private readonly IRendezvousChannel<TOutcome> _outcomeChannel;
```

`_commandMessageChannel` transfers commands and workflow termination notifications from the async workflow to the adapter. `_outcomeChannel` transfers command outcomes from the adapter to the async workflow.

The two channels form the communication protocol between the participants. From the workflow's perspective, `ExecuteAsync` sends a command and waits for its outcome. From the adapter's perspective, `AdvanceAsync` supplies an outcome and waits for the next command message.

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

When `ExecuteAsync` is invoked, the context sends a command message through `_commandMessageChannel` and waits for the corresponding outcome through `_outcomeChannel`. The workflow remains suspended at that operation until the outcome is received.

If either channel reports a shutdown request, the context propagates it through `WorkflowShutdownException`, allowing the asynchronous workflow to terminate.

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

The adapter starts the asynchronous workflow but does not immediately let it proceed. `StartWorkflowAsync` first waits for an outcome through `_outcomeChannel`. This initial handoff activates the workflow.

After activation, the workflow executes until it reaches an `ExecuteAsync` call. The context then sends a command through `_commandMessageChannel` and waits for its outcome. Meanwhile, `AdvanceAsync` supplies that outcome and receives the next command message.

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

Accesses to a workflow coroutine instance are expected to be serialized, which is guaranteed by the semaphore in this implementation. The semaphore may not be necessary in the real implementation when serialization is already guaranteed by the caller.

## What's Next

With the async workflow adapter in place, the next post will focus on designing the execution engine. The discussion will cover the engine's responsibilities, its interaction with workflow coroutines, and how command execution fits into the overall workflow execution model.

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

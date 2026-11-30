---
title: "[Graphene's Journal] Part 2: Taking Control of Orchestration"
description: "Representing imperative workflow scripts as asymmetric coroutines and establishing synchronous handoff between workflows and their execution engine."
date: 2026-11-30
tags:
  - Graphene
draft: true
---

## The Need for External Control

In the previous post, I introduced the payment workflow and the idea of Durable Execution.

The workflow is written as ordinary imperative code. However, its execution is not supposed to be entirely autonomous. The execution engine needs to control its progression: it decides when the workflow advances, handles the commands it produces, and provides their outcomes.

Consider the payment workflow introduced in the previous post:

```csharp
async Task PaymentWorkflow(OrderInfo orderInfo)
{
    var paymentInfo = await CreatePayment(orderInfo.OrderId, orderInfo.Total, orderInfo.Currency);

    var paymentStatus = "pending";

    RegisterExternalSignal("payment", (PaymentStatusSignal signal) =>
    {
        paymentStatus = signal.Status;
    });

    await SendPaymentEmail(orderInfo.CustomerId, paymentInfo.PaymentLink);

    var timedOut = await Wait(() => paymentStatus != "pending", GATEWAY_TIMEOUT);

    if (timedOut)
    {
        paymentStatus = await GetPaymentStatus(paymentInfo.Reference);
    }

    if (paymentStatus == "success")
    {
        await NotifyPaymentSuccess(orderInfo.OrderId);
    }
    else
    {
        await NotifyPaymentFailure(orderInfo.OrderId);
    }
}
```

The code expresses the business process, but the execution engine needs an explicit opportunity to take control at each operation boundary.

We need an execution model that preserves the natural structure of imperative code while allowing an external driver to control its progression.

## Asymmetric Coroutines

One way to achieve this is to represent the workflow as an asymmetric coroutine, conceptually:

```csharp
interface IAsymmetricCoroutine<TYielded, TResumed>
{
    public TYielded? Next(TResumed resumed);
}
```

An asymmetric coroutine establishes a caller-callee relationship. The caller resumes the coroutine, and the coroutine executes until it yields control back to the caller.

For Graphene, the execution engine acts as the caller, while the workflow is the coroutine.

The interaction follows this cycle:

1. The execution engine resumes the workflow.
2. The workflow executes until it produces a command.
3. The workflow yields the command and transfers control to the execution engine.
4. The execution engine processes the command and obtains its outcome.
5. The execution engine resumes the workflow with that outcome.

This gives the execution engine explicit control over the workflow's progression without requiring the business process to be expressed as a manually constructed state machine.

## Synchronous Handoff

The interaction between the workflow and execution engine can be expressed as synchronous handoff.

From the workflow's perspective, executing an operation is a function call that returns an outcome. From the execution engine's perspective, that call is a handoff: the workflow submits a command and relinquishes control until the engine provides the corresponding outcome.

There are two directions of communication:

- **Workflow to execution engine:** Submit a command and yield control.
- **Execution engine to workflow:** Provide the command outcome and resume execution.

The handoff establishes a synchronization point between the two participants. Neither can independently advance beyond it.

This is a language-independent abstraction. Different programming languages may require different mechanisms to implement it, but the underlying interaction remains the same.

## Representing Workflow Execution

With asymmetric coroutines and synchronous handoff, we can represent an imperative workflow as an execution unit driven externally.

The workflow retains its imperative structure, while the execution engine controls when it advances and how it receives the outcomes of its operations.

This is the execution model Graphene will use.

The next post will explore how to implement this model in C#, using rendezvous channels and asynchronous synchronization primitives to bridge ordinary async workflow code with the generator-style interface expected by the execution engine.
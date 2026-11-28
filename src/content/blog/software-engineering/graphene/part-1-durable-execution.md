---
title: "[Graphene's Journal] Part 1: Durable Execution"
description: "The problem Graphene is built to solve: running orchestration code through failure and recovery."
date: 2026-11-28
tags:
  - Graphene
draft: false
---

## The code we want to write

Consider a payment workflow written as ordinary orchestration code:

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

This code describes one payment process. It creates a payment, registers for its status signal, sends the customer the payment link, waits for the payment gateway's signal or timeout, obtains the finalized status if it times out, and sends one of the two notifications.

This is the kind of orchestration code we want to write. The payment process stays in one place and its business progression remains visible in the code.

Behind it are concerns such as checkpointing for quick recovery after a process crash, scheduling work that must continue later, and handling transient errors. These are part of what makes the payment process reliable, even though they are not part of its business logic.

## Durable Execution

Durable Execution is a programming model built to handle those concerns. It virtualizes execution, decoupling a workflow from the lifetime of any single process so that once started, it is guaranteed to run to completion. A single workflow can run, crash, suspend, and resume over time across a series of different processes, and even different machines.

In the payment workflow above, this means:

- If the process crashes after `SendPaymentEmail`, the workflow does not start over from `CreatePayment` or lose `paymentInfo`. It resumes from where it stopped, potentially in another process or on another machine.
- Waiting for the `"payment"` signal or `GATEWAY_TIMEOUT` does not require a process to stay alive the whole time, even if the wait lasts for days. When the signal arrives or the timeout expires, execution continues.
- If `NotifyPaymentSuccess` fails because a service is briefly unavailable, it is retried instead of failing the whole workflow.

The orchestration code describes the business process. Durable Execution provides the mechanisms needed to execute it reliably.
## Graphene

Graphene is my attempt at a library that provides this model, so orchestration code like the payment workflow above can be written as ordinary code and run durably. In the next posts, I'll go through how it's built.

---
title: "[Graphene's Journal] Part 4.5: Revisiting Trace Stability"
description: "Revisiting the concurrency guarantees of Graphene's execution model after identifying a flaw in the original scheduling design."
date: 2026-12-07
tags:
  - Graphene
draft: false
---

In [Part 4](/blog/software-engineering/graphene/part-4), I introduced trace stability as a property required to safely execute the same workflow instance concurrently across multiple workers. I used it to reason about concurrent attempts of the same task and concluded that compatible execution histories were sufficient to make these attempts safe.

After working through the design further, I found a flaw in that reasoning.

This post documents the counterexample, how I approached the problem, and the consistency property I eventually arrived at.

## The Flaw in Trace Stability

Recall that we have two types of tasks for a Workflow Instance:

- Advancing the main orchestration.
- Handling notifications.

Consider a situation where the next task in the task queue is advancing the orchestration. Worker A owns the instance and starts executing from execution history $E$. It advances the orchestration, producing two execution events:

$$
E \longrightarrow E + (e_1,e_2)
$$

While executing, Worker A loses its lease. Worker B subsequently takes ownership of the instance. Since Worker A has not committed its execution history, Worker B also starts from $E$.

Suppose Worker B only advances the orchestration to:

$$
E \longrightarrow E + (e_1)
$$

and successfully commits.

Now consider the side effect associated with $e_2$. It may already have happened when Worker A executed it, but $e_2$ was never committed to the execution history. The fencing token prevents Worker A from committing, but it cannot undo the side effect.

The problem is that these two execution histories are perfectly compatible under our original definition of trace stability:

$$
E + (e_1) \preceq E + (e_1,e_2)
$$

Yet we have an inconsistency between the side effects that have happened and the execution history that was committed.

This is where I realized that trace stability was not the property we actually needed to preserve.

## Different Requirements for Different Task Types

Looking at the two task types more closely, I realized that they have different requirements.

### Advancing the Main Orchestration

For orchestration advancement, we need a stable execution boundary.

In Part 4, I proposed bounding an advancement task using a time budget. This is insufficient because two workers executing the same task may stop at different points simply because they have different execution speeds or encounter different scheduling conditions.

A straightforward correction is to execute until reaching a true wait or until at most $n$ commands have been executed.

For every starting execution history $E$, executing the advancement task should always produce the same resulting execution history $F$:

$$
\text{Advance}(E)=F
$$

There is also a command-level guarantee we rely on. Given an execution history $E$ and its next available command, we must be able to execute that logical command multiple times concurrently and still obtain the same outcome, while its side effect happens exactly once.

Together, these guarantees ensure that concurrent attempts of an advancement task produce identical execution events and reach the same execution boundary.

### Handling Notifications

Notification handling has different requirements.

Handling notifications, including external signals and wait timeout triggers, is side-effect-free before commit. The only side effects happen when we commit, which updates the execution history and waiting state.

Because the Notification Inbox preserves notification ordering, two workers may process different numbers of notifications while still producing compatible results.

For example, one worker might process:

$$
N_1=[n_1,n_2]
$$

while another processes:

$$
N_2=[n_1,n_2,n_3]
$$

The first worker's processing is a prefix of the second worker's processing. If the second worker loses its lease, its additional work is simply discarded. Since notification handling has no external side effects, there is no inconsistency to worry about.

Therefore, notification handling does not need a stable execution boundary in the same sense as orchestration advancement.

## A More Precise Consistency Property

This led me to reconsider what consistency property we actually need.

The consistency property concerns potential execution histories produced by execution attempts. Each such history starts from a committed execution history and extends it with events produced locally by the execution attempt.

We can represent a potential execution history as alternating segments of notification handling and orchestration advancement:

$$
E=N_1+A_1+N_2+A_2+\cdots+N_k+A_k+N_{k+1}
$$

Here, $N_i$ represents a segment of execution events produced by handling notifications, while $A_i$ represents a segment produced by advancing the orchestration. A notification segment may be empty.

Now consider two potential execution histories for committing, $E_1$ and $E_2$, of the same instance:

$$
E_1=N_1^1+A_1^1+\cdots+N_k^1+A_k^1+N_{k+1}^1
$$

$$
E_2=N_1^2+A_1^2+\cdots+N_l^2+A_l^2+N_{l+1}^2
$$

Without loss of generality, assume $k\leq l$.

The consistency property we need is that all completed segments must be identical:

$$
\forall i\in[1,k],\quad N_i^1=N_i^2
$$

$$
\forall i\in[1,k],\quad A_i^1=A_i^2
$$

Furthermore, the two remaining notification segments must be prefix-compatible. That is, either:

$$
N_{k+1}^1\preceq N_{k+1}^2
$$

or:

$$
N_{k+1}^2\preceq N_{k+1}^1
$$

Equality here includes both commands and their outcomes.

In other words, all completed notification-handling and orchestration-advancement segments must be identical. Only the final notification-handling segment may differ in length, and even then, the two segments must have a common prefix.

This property captures the different execution requirements of our two task types.

## Proving the Consistency Property

There is one more observation that makes proving this property considerably easier.

The committed execution histories of an instance are totally ordered by the prefix relation. Every successful commit extends the previously committed execution history, so committed histories cannot form divergent branches.

We can use this fact to prove the consistency property for potential execution histories for committing.

Consider any two potential execution histories for committing, each starting from a committed execution history. Since committed histories are totally ordered, their starting histories must be equal or one must be a prefix of the other.

We can therefore compare the executions by considering the sequence of committed task results between their starting points.

Each successful commit appends a complete task result to the execution history. The two task types preserve the required consistency in different ways:

- Handling notifications may extend the current notification segment by a prefix of the notifications being processed.
- Advancing the orchestration always produces the same complete advancement segment from a given starting execution history.

Consequently, as we move through the ordered sequence of committed histories, notification segments can only be extended by compatible prefixes, while completed orchestration advancement segments remain identical.

Applying these properties successively to the committed task results, and then to the uncommitted work of the two execution attempts, establishes the consistency property.

This gives us the required guarantee for potential execution histories for committing, independently of worker ownership or whether an execution attempt will eventually commit successfully.

## Revisiting the Scheduling Design

The task queue design from Part 4 remains applicable. It serializes the logical tasks of each workflow instance, while fencing tokens prevent stale workers from committing.

What needed correction was our argument about concurrent task execution.

Compatible execution-history prefixes alone are insufficient. We need to account for the different side-effect semantics of orchestration advancement and notification handling.

The corrected design has two distinct guarantees:

- Orchestration advancement has a stable execution boundary. Concurrent executions of the same logical command produce the same outcome, and its side effect happens exactly once.
- Notification handling is side-effect-free before commit, so different processing lengths are safe as long as their results preserve notification ordering.

The consistency property follows from these guarantees and the total ordering of committed execution histories.

This is a correction to the reasoning in Part 4, and an important one. The original counterexample helped expose exactly which guarantee was missing.

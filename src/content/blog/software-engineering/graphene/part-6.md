---
title: "[Graphene's Journal] Part 6: Scheduling Across Consistency Boundaries"
description: "Unifying instance execution into a single task type, introducing a persisted task slot with two commit modes, and handling at-least-once delivery races."
date: 2026-12-23
tags:
  - Graphene
draft: false
---

In [Part 5](/blog/software-engineering/graphene/part-5), I implemented `WorkflowExecutionContext`, the in-memory execution core. That covers how a single worker replays history, advances orchestration up to a stable boundary, handles notifications, and handles transient failures.

What remains is the outer scheduling layer. In [Part 4](/blog/software-engineering/graphene/part-4), I sketched a task queue with two separate task types (advancing the orchestration and handling notifications) and assumed a task could even commit multiple times on redelivery. [Part 4.5](/blog/software-engineering/graphene/part-4.5) replaced that with a stricter consistency property, and I now need a scheduling design that aligns with it.

## One Unified Task: `ExecuteInstance`

In Part 4, orchestration advancement and notification handling were separate task types. Instead of managing two separate task types in the scheduling layer, I unified them into one task type simply to keep the design simple, and because it matches the structure behind Part 4.5's consistency property:

```text
ExecuteInstance(max) = Sequence([Advance(max), HandleNotifications()])
```

This matches Part 4.5 directly:

1. `Advance(max)` runs first against the already-committed Execution History $E$. Every worker starting from $E$ executes the exact same advancement segment $A$ and external side effects up to the stable boundary (a true wait, termination, or `max` advancements).
2. `HandleNotifications()` runs second against a bounded slice of notifications from the inbox. Even if the inbox grows concurrently while a worker stalls and another takes over, $A$ is already fixed, and the trailing notification segments remain side-effect-free before commit and prefix-compatible ($N_1 \preceq N_2$).

The order here is strict. `Advance` must precede `HandleNotifications`. Running notification handlers first without an intervening commit would let uncommitted, variable-length notification slices alter `Advance`'s external side effects.

A few guards keep this clean in practice:

- If `Advance(max)` ends in `Completed`, `Failed`, or `TransientlyFailed`, `HandleNotifications()` is skipped (and `WorkflowExecutionContext.HandleNotifications` rejects terminated instances anyway).
- When the instance is already waiting, `WorkflowExecutionContext.Advance(max)` sees that it is waiting and returns `Waiting(0)` immediately without calling the driver, so the prefix check costs almost nothing.
- `HandleNotifications()` reads at most a bounded slice per turn so a burst of signals keeps each turn bounded.

## Consistency Boundaries and Same-Transaction Scheduling

To reason about races cleanly, it helps to make the consistency boundaries explicit:

- **Instance Store (ACID per instance):** Holds Execution History, instance statuses (waiting, suspended, terminated), the inbox consumption cursor, `TaskSlot`, and `Version`.
- **Notification Inbox:** An ordered buffer of incoming signals and wait timeouts, outside the Instance Store's consistency boundary. Inbox consumption state lives in the **Instance Store** boundary, not the inbox boundary.
- **Execution Environment (External):** Action execution and wait timeout registration (`InstanceId`, `Progression`).

Across these boundaries, task scheduling follows one rule: a task is **scheduled in the same transaction** as the state change that requires it, while **handling** that task happens asynchronously later by a worker.

Scheduling in the same transaction does not mean handling in the same transaction. Every asynchronous execution across boundaries is **at-least-once**, meaning deliveries can be duplicated, delayed, or reordered.

An `ExecuteInstance` turn flows across those boundaries as follows:

```mermaid
flowchart TD
    A["Scheduled ExecuteInstance"] -.->|"at-least-once"| B["Load and Replay"]
    B --> C["Advance(rem)"]
    C <-.->|"actions and timers"| D["Execution Environment"]
    C --> E["HandleNotifications"]
    E <-.->|"read slice"| F["Notification Inbox"]
    E --> G["Commit (Successful or Suspended)"]
    G -.->|"ACID update + schedule next"| H["Instance Store"]
```

## The Task Slot and Two Commit Modes

Inside the Instance Store boundary, each instance has a single **`TaskSlot`** that tracks the current task state (either empty, or holding `ExecuteInstance` and its remaining advancement budget). A worker loads the instance, executes the task in the slot, and finishes with one of two commit modes:

- **Successful Commit:** In one atomic transaction, persists the new execution events, updated statuses, and inbox cursor, **clears `TaskSlot`**, increments `Version`, and (if not terminated) schedules a `FillTaskSlot` task in the same transaction.
- **Suspended Commit:** When `Advance` stops halfway on a transient failure after $m$ steps, persists the $m$ completed events, updated statuses, inbox cursor, and the turn's successful advancement count (reducing the remaining budget to `rem - m`), **without clearing `TaskSlot`**, increments `Version`, and does not schedule `FillTaskSlot`.

Leaving `TaskSlot` occupied while suspended protects the unfinished boundary: incoming notifications stay buffered in the inbox, and no slot-filling task can overwrite the slot. When an operator manually resumes the instance, the resume transaction clears the suspended status and schedules `ExecuteInstance` in the same transaction without bumping `Version`. The next worker picks up the existing `TaskSlot`, completes the remaining advancements to reach the original boundary, and then drains any buffered notifications.

```mermaid
flowchart TD
    Created(["Instance Created"]) -->|"Fill slot"| Filled["SlotFilled"]
    Filled -->|"Commit: !IsTerminated"| Empty["SlotEmpty"]
    Empty -->|"FillTaskSlot wins"| Filled
    Filled -->|"Commit: Suspended"| Susp["Suspended"]
    Susp -->|"Manual Resume"| Filled
    Filled -->|"Commit: IsTerminated"| Term(["Terminated"])
```

## Filling the Task Slot ("First-Write Win")

A `FillTaskSlot` task is scheduled from two places:

1. In the same transaction as a **Successful Commit** (when necessary).
2. In the same transaction as **Notification Arrival** inside the Notification Inbox boundary.

```mermaid
flowchart TD
    subgraph Inbox["Notification Inbox"]
        N["Notification Arrival"] -->|"same tx"| InQ["Schedule FillTaskSlot"]
    end

    subgraph Instance["Instance Store"]
        C["Successful Commit (!IsTerminated)"] -->|"same tx"| InstQ["Schedule FillTaskSlot"]
    end

    InQ -.->|"at-least-once"| R["FillTaskSlot: check Inbox and readiness"]
    InstQ -.->|"at-least-once"| R
    R -.->|"first-write win"| F["Fill TaskSlot + schedule ExecuteInstance"]
```

Inside the Instance Store boundary, `FillTaskSlot` follows a strict **"first-write win"** rule. It checks readiness and necessity: if `TaskSlot` is occupied, or the instance is suspended or terminated, or no work is pending (waiting with no unconsumed notifications in the inbox), it **does nothing**. Only when the slot is empty, the instance is runnable, and work exists does it fill `TaskSlot` and schedule `ExecuteInstance` in the same transaction, leaving `Version` unchanged.

There is a subtle reason why `Successful Commit` must schedule `FillTaskSlot` whenever the instance has not terminated, even if it is waiting:

1. Suppose a worker is mid-turn (`TaskSlot` is occupied).
2. A notification $N$ arrives in the inbox and schedules `FillTaskSlot`.
3. That `FillTaskSlot` runs before `Successful Commit`, sees `TaskSlot` is occupied, and does nothing.
4. Immediately after, `Successful Commit` clears `TaskSlot` while the instance is waiting.

```mermaid
sequenceDiagram
    participant Inbox as Notification Inbox
    participant Fill as FillTaskSlot Runner
    participant Inst as Instance Store
    participant W as Worker

    Note over Inst: TaskSlot occupied, IsWaiting = false

    Inbox->>Inbox: Append N1 and schedule FillTaskSlot
    Inbox-->>Fill: Deliver FillTaskSlot
    Fill->>Inst: Check readiness
    Inst-->>Fill: TaskSlot occupied, do nothing

    W->>Inst: Successful Commit (IsWaiting = true)
    Inst-->>W: Clear TaskSlot and schedule FillTaskSlot

    Inst-->>Fill: Deliver post-commit FillTaskSlot
    Fill->>Inbox: Check notifications past InboxCursor
    Inbox-->>Fill: Unconsumed notifications exist
    Fill->>Inst: Fill TaskSlot (first-write win)
```

If `Successful Commit` skipped scheduling `FillTaskSlot` simply because the instance was waiting, $N$ would remain stranded in the inbox. Scheduling `FillTaskSlot` on every non-terminated commit guarantees a post-commit check runs after `TaskSlot` is cleared. If notifications arrived during the turn, the post-commit check sees unconsumed entries and fills the slot; otherwise, it sees nothing pending and does nothing.

Because `FillTaskSlot` is delivered at-least-once and inspects the inbox outside the instance transaction, the instance update re-verifies readiness (slot empty, not suspended or terminated) and that work is still pending inside the Instance Store boundary, so delayed deliveries from earlier turns do nothing.

## Handling At-Least-Once `ExecuteInstance`

Once `TaskSlot` is filled (or an instance is manually resumed), `ExecuteInstance` is scheduled in the same transaction. Because delivery is at-least-once, workers can receive duplicate deliveries, delayed deliveries from earlier turns, or concurrent deliveries when a worker stalls.

Each scheduled `ExecuteInstance` task carries the instance's `Version`, which advances only on commits (`Successful Commit` and `Suspended Commit`):

- On pickup, the worker loads the instance and checks that `Version` matches, `TaskSlot` is occupied, and the instance is active (not suspended or terminated).
- After executing the turn, the worker commits (`Successful Commit` or `Suspended Commit`) guarded by that same `Version`, incrementing `Version` in the same transaction.

Keeping `Version` unchanged on `FillTaskSlot` and `Manual Resume` ties `Version` strictly to completed turns. If two workers run `ExecuteInstance(Version)` concurrently for the same turn, both start from the same committed history $E$ and produce identical `Advance` segments and prefix-compatible notifications under Part 4.5. Whichever worker commits first bumps `Version`, which rejects the other worker's commit.

Once a turn finishes (`Successful Commit` or `Suspended Commit`), `Version` advances, so any delayed `ExecuteInstance` delivery from an earlier turn or from before a suspension fails the `Version` check and is dropped.

| Operation | Preconditions | Effect |
| :--- | :--- | :--- |
| **`FillTaskSlot`** | Slot empty, active (not suspended or terminated), work needed | Fill `TaskSlot`, schedule `ExecuteInstance(Version)` (`Version` unchanged) |
| **`Successful Commit`** | `Version` matches | Persist state, clear `TaskSlot`, `Version++`, schedule `FillTaskSlot` if not terminated |
| **`Suspended Commit`** | `Version` matches | Persist progress and suspended state, keep `TaskSlot`, `Version++` |
| **`Manual Resume`** | Instance suspended | Clear suspended state, schedule `ExecuteInstance(Version)` (`Version` unchanged) |

Concurrent and delayed `ExecuteInstance` deliveries across suspension and resume behave as follows:

```mermaid
sequenceDiagram
    participant Inst as Instance Store
    participant W1 as Worker 1
    participant W2 as Worker 2

    Note over Inst: TaskSlot filled, Version = 1

    W1->>Inst: Load(Version = 1)
    Inst-->>W1: History and TaskSlot (Version = 1)
    Note over W1: Stalls during execution

    Inst-->>W2: Redeliver ExecuteInstance(Version = 1)
    W2->>Inst: Load(Version = 1)
    Inst-->>W2: History and TaskSlot (Version = 1)

    W2->>Inst: Suspended Commit (Version = 1)
    Inst-->>W2: Accepted (Version = 2, IsSuspended = true)

    W1->>Inst: Late Commit (Version = 1)
    Inst-->>W1: Rejected (stale Version)

    Note over Inst: Manual Resume (IsSuspended = false, Version = 2)

    Inst-->>W1: Delayed ExecuteInstance(Version = 1)
    W1->>Inst: Load(Version = 1)
    Inst-->>W1: Rejected (stale Version)

    Inst-->>W2: Deliver ExecuteInstance(Version = 2)
    W2->>Inst: Load(Version = 2)
    Inst-->>W2: History and TaskSlot (Version = 2)
```

## Closing

With a single `ExecuteInstance` task, a `TaskSlot` inside the instance's consistency boundary, two commit modes, pure first-write-win slot filling, and commit-based `Version` checks, the scheduling layer now lines up with the consistency model from Part 4.5 and the execution core from Part 5.

---
title: Retries and timeouts
description: 'The two controls for handling failure: retry strategies and three independent timeout bounds.'
icon: arrow-clockwise
weight: 9
variants: +flyte +union
mermaid: true
---

# Retries and timeouts

Retries and timeouts are the two primary controls for handling failure on a Flyte task.
Long-running tasks fail and stall in many ways: a transient network blip, a flaky third-party
API, a slow scheduler, a runaway loop, a hung container. Retries decide *whether to try again*;
timeouts decide *how long to wait before giving up*. Used together they keep your workflows
reliable in the face of transient failures while preventing a single stuck attempt from
burning resources indefinitely.

Both can be configured in the `@env.task` decorator or supplied per-call with `override`.
Neither can be set on the `TaskEnvironment` definition itself.

## The action lifecycle

Every attempt of a task moves through a sequence of phases. Knowing the phases makes the
timeout controls obvious, because each timeout bounds a specific stretch of this timeline:

| Phase | What's happening |
| --- | --- |
| **Queued** | The action has been accepted and is waiting to be scheduled onto the cluster. |
| **Waiting for resources** | Scheduled, but waiting for compute (pods, GPUs, quota) to become available. |
| **Initializing** | Resources are in hand; the pod is starting (image pull, init containers, sidecars). |
| **Running** | Your code is actively executing. |
| **Succeeded / Failed / Timed out / Aborted** | Terminal phases. |

The diagram below shows one attempt, plus a second attempt after a retry, and which control
governs each part of the timeline:

```mermaid
gantt
    title Which control covers which part of the timeline
    dateFormat X
    axisFormat %Ss

    section Attempt 1
    Queued                  :q1, 0, 2
    Waiting for resources   :w1, 2, 5
    Initializing            :i1, 5, 6
    Running (your code)     :r1, 6, 11

    section Per-attempt bounds
    max_queued_time         :crit, 0, 6
    max_runtime             :active, 6, 11

    section Attempt 2 (after a retry + backoff)
    Queued -> Running       :q2, 14, 25

    section Across all attempts
    deadline                :done, 0, 27
```

In short:

- **`max_queued_time`** bounds the time spent *waiting to run* (Queued + Waiting for resources + Initializing). It resets on every attempt.
- **`max_runtime`** bounds the time spent *running your code*. It resets on every attempt.
- **`deadline`** bounds the *total* wall-clock from the first time the action was queued until it reaches a terminal phase: across every attempt, user retries and platform retries alike.

{{< variant flyte >}}
{{< markdown >}}
> [!NOTE]
> Open-source Flyte enforces `max_queued_time` from v2.0.59. Earlier releases accept the setting, but an
> attempt can wait to run for any length of time. On the open-source backend, the bound stops once the attempt
> reaches Initializing, so it covers only Queued and Waiting for resources. The open-source backend reports a queued
> timeout as the base `flyte.errors.TaskTimeoutError`, not as `flyte.errors.MaxQueuedTimeExceededError` (see below).
{{< /markdown >}}
{{< /variant >}}

## Retries

A retry is a fresh attempt at executing a failed action. Each retry runs in a brand-new pod,
so nothing from the failed attempt (local files, in-memory state) carries over.

The code for the retry examples below can be found on
[GitHub](https://github.com/unionai/unionai-examples/blob/main/v2/user-guide/task-configuration/retries-and-timeouts/retries.py).

First we import the required modules and set up a task environment:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/retries.py" fragment="import-and-env" lang="python" >}}

### Retry count

The simplest form passes an integer. A "retry" is any attempt after the first, so `retries=3`
means up to **4 attempts** in total (1 original + 3 retries):

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/retries.py" fragment="retry-count" lang="python" >}}

This is the right default for genuinely transient failures (a dropped connection, a brief
`503` from a dependency) where simply trying again is likely to succeed.

### Retries with exponential backoff

Retrying immediately is exactly the wrong thing to do against a downstream that is *already
struggling*: back-to-back retries pile load onto a service that needs room to recover.
A `flyte.RetryStrategy` with a `flyte.Backoff` policy inserts a growing delay between attempts
so a recovering dependency gets breathing room:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/retries.py" fragment="retry-backoff" lang="python" >}}

The delay before the n-th retry (0-indexed) is `min(base * factor**n, cap)`. With the values
above the five delays are 10s, 20s, 40s, 80s and 160s. The `cap` is what keeps an
aggressive `factor` from growing into hours; it is required whenever `factor > 1`.

### Skip retries for failures that can't be fixed

Some failures will never succeed no matter how many times you try: an invalid input, a
malformed config, a permission that was never granted. Retrying them just wastes the budget
(and the wall-clock) before the inevitable failure. Raise
`flyte.errors.NonRecoverableError` to signal that a failure is terminal: the action fails on
the spot, on attempt #1, with no retries consumed even when `retries` is set:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/retries.py" fragment="non-recoverable" lang="python" >}}

Finally, configure Flyte and run:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/retries.py" fragment="run" lang="python" >}}

### User and system failures

A failed attempt is either a user failure or a system failure. Each kind has its own retry limit.

| | User failure | System failure |
| --- | --- | --- |
| **Causes** | An exception in your code, a non-zero exit, a `max_runtime` or `max_queued_time` timeout, or a task that didn't fit its resources. | A failure of the underlying infrastructure: a lost node, a preempted spot instance, an infrastructure error. |
| **Retry limit** | `retries`, which defaults to 0. | Set by the platform. The platform retries system failures even when the task sets no `retries`. |
| **Delay between retries** | The `flyte.Backoff` of the retry strategy. No delay by default. | Set by the platform. |

A task didn't fit its resources when one of these happens:

- It is killed for running out of memory.
- It is evicted for writing more to local disk than the `disk` value of its `flyte.Resources` allows.
- It is evicted from a node that ran low on a resource the task was using more of than it requested.

These are user failures, so they use the task's `retries`. An automatic retry runs the task again with the same resources and usually fails the same way. To run the task again with more memory or disk, catch the error in the parent task and call the task with `override`. See [Catching and recovering from errors](../task-programming/error-handling#catching-and-recovering-from-errors).

{{< variant union >}}
{{< markdown >}}
A system failure doesn't use one of the task's `retries`, and a user failure doesn't use a system retry. Every retry of either kind starts a new attempt. With `retries=3` and the default limit of 4 system retries, a task can run up to 8 attempts: the 1st one, 3 user retries, and 4 system retries.

The console's attempt picker shows which limit each failed attempt counted against. See [View logs in the console](../task-deployment/view-logs#view-logs-in-the-console).
{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}
The open-source Flyte backend retries a system failure within the same attempt, so it doesn't use one of the task's `retries`.
{{< /markdown >}}
{{< /variant >}}

Both kinds of retry count against the `deadline` (see below), because the deadline bounds the total wall-clock time of the action.

> [!NOTE]
> Retries run the task from the beginning, so your task logic should be idempotent.
> Avoid relying on local state from a previous attempt, and make any external side effects safe to repeat.

### Limit system retries

{{< variant union >}}
{{< markdown >}}
By default, the platform gives up after 5 attempts that end in a system failure. It waits 2, 4, 8, and 16 seconds before the 4 system retries. A persistent infrastructure problem fails the action after those 30 seconds of backoff plus the time each attempt takes to fail. That time can be minutes: a lost node, for example, is detected only after its heartbeats stop.

To allow fewer system retries for a task, set `on_system_error` on its `flyte.RetryStrategy`. Use it for a task whose attempts are expensive to repeat, for example one that holds GPUs for hours:
{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}
By default, the open-source Flyte backend allows 3 system failures per attempt, and a 4th fails the task. The limit is the backend's `maxSystemFailures` setting. The example below sets `on_system_error`, which lowers the limit for one task on Union. The open-source backend accepts the setting and doesn't apply it:
{{< /markdown >}}
{{< /variant >}}

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/retries.py" fragment="system-retries" lang="python" >}}

`on_system_error` requires `flyte` 2.17.0 or later.

{{< variant union >}}
{{< markdown >}}
`on_system_error` only lowers the limit. A value above the platform's limit of 4 system retries has no effect.

To set the delay before each system retry as well, pass a `flyte.RetryStrategy` with a `flyte.Backoff`. It replaces the platform's delays for this task:
{{< /markdown >}}
{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/retries.py" fragment="system-retries-backoff" lang="python" >}}
{{< markdown >}}
`on_system_error=0` turns system retries off. Together with `count=0`, the task runs 1 attempt, whatever the failure:
{{< /markdown >}}
{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/retries.py" fragment="no-system-retries" lang="python" >}}
{{< /variant >}}

{{< variant union >}}
{{< markdown >}}
An [interruptible](./interruptible-tasks-and-queues) task runs its final attempt on on-demand compute. An attempt is final when the task has neither a user retry nor a system retry left. A task with `count=0` and `on_system_error=0` therefore never runs on spot compute. If an interruptible task fails after repeated preemptions without running on on-demand compute, it still had user retries left: with `retries=3` and no user failure, no attempt is final, and the 5th preemption fails the task.
{{< /markdown >}}
{{< /variant >}}

For workloads on spot/preemptible compute, see also [Behavior on preemption](./interruptible-tasks-and-queues#behavior-on-preemption), which describes how preempted interruptible tasks are rescheduled.

### Override retries for one call

`override` sets the retries for a single call of a task. It replaces the task's whole retry strategy, so pass `count` and `on_system_error` together when the call needs both:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/retries.py" fragment="override-retries" lang="python" >}}

## Timeouts

A timeout is a wall-clock bound that, when exceeded, terminates the action with phase
**Timed out**. Without one, a stuck attempt has no natural end: a task waiting on a hung socket
or starved for a GPU that never frees up can sit there for hours. The `timeout` parameter takes
a `flyte.Timeout` value carrying any combination of three independent bounds, each optional: an
unspecified bound is unlimited.

The code for the timeout examples below can be found on
[GitHub](https://github.com/unionai/unionai-examples/blob/main/v2/user-guide/task-configuration/retries-and-timeouts/timeouts.py).

First, the imports and environment:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/timeouts.py" fragment="import-and-env" lang="python" >}}

### `max_runtime`: bound a single attempt's execution

`max_runtime` caps the time an attempt spends in the **Running** phase. It's the answer to
"how long should one run of this code take?" Use it to reap a hung container so a retry can
take over instead of letting a wedged process run forever. It is per-attempt and resets on
each retry.

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/timeouts.py" fragment="max-runtime" lang="python" >}}

### `max_queued_time`: fail fast when capacity isn't available

`max_queued_time` caps the time an attempt spends *waiting to run* (the **Queued**,
**Waiting for resources** and **Initializing** phases) before execution begins. It answers "how long am I willing
to wait for this to even start?" When a task asks for a scarce resource (a specific GPU, a
large node) that the cluster can't currently supply, this bound makes it fail fast instead of
stalling indefinitely. It is per-attempt and resets on each retry.

{{< variant flyte >}}
{{< markdown >}}
> [!NOTE]
> Open-source Flyte enforces this bound from v2.0.59; earlier releases never fail an attempt for exceeding
> `max_queued_time`. On the open-source backend, the bound stops once the attempt reaches Initializing. When the
> bound fires on the open-source backend, the parent task receives the base
> `flyte.errors.TaskTimeoutError`, not `flyte.errors.MaxQueuedTimeExceededError`, so a handler for
> `MaxQueuedTimeExceededError` doesn't catch it.
>
> From v2.0.60, when Kubernetes rejects a task's pod because a namespace ResourceQuota is used up, open-source Flyte keeps the
> attempt in **Waiting for resources** and tries to create the pod again, without using a retry. `max_queued_time` and
> `deadline` bound this wait; without either, the task waits until the quota has room or the run is aborted. A task
> whose request or limit is larger than the quota's hard limit fails at once with `QuotaRequestExceedsHardLimit`, even
> with retries left.
{{< /markdown >}}
{{< /variant >}}

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/timeouts.py" fragment="max-queued-time" lang="python" >}}

On a Union backend, when the budget runs out, the parent task receives `flyte.errors.MaxQueuedTimeExceededError`. Catch it to try a
different GPU type instead of failing the whole run; see
[Falling back when GPU capacity isn't available](../task-programming/error-handling#falling-back-when-gpu-capacity-isnt-available).

### `deadline`: bound the total wall-clock

`deadline` is the strongest of the three: an absolute budget on total wall-clock, measured from
the first time the action was queued to the moment it reaches a terminal phase: across **all**
attempts, including platform-driven system retries. It answers "what is the total time budget
for this work, no matter what?" Use it when a downstream consumer needs a definite outcome by a
certain time: with `retries=5` and `max_runtime=1h` alone, an action could legally consume six
hours plus queue time before giving up. A `deadline` puts a hard ceiling on that.

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/timeouts.py" fragment="deadline" lang="python" >}}

When the `deadline` fires mid-attempt, the action terminates immediately as **Timed out**,
regardless of remaining retry budget or per-attempt timer state.

### Combining the bounds

The three bounds are orthogonal and can be set together. A common shape is a per-attempt
runtime cap, a queue-wait cap, and an absolute ceiling on the whole thing:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/timeouts.py" fragment="all-bounds" lang="python" >}}

For backward compatibility, a bare `int` (seconds) or `timedelta` passed to `timeout` is
interpreted as `max_runtime`:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/timeouts.py" fragment="timeout-shorthand" lang="python" >}}

## Combining retries and timeouts

Retries and timeouts compose, and the per-attempt versus absolute distinction is what makes the
combination expressive. Because `max_runtime` and `max_queued_time` are per-attempt, they retry
normally: each timed-out attempt counts as a failure and the next attempt gets a fresh budget.
Because `deadline` is absolute, it overrides retries entirely: once it fires, no further
attempts run.

| Timeout | With `retries` set | Without `retries` |
| --- | --- | --- |
| `max_runtime` | Each attempt is reaped at the budget and retried until retries are exhausted. | First timeout is final. |
| `max_queued_time` | Each attempt is reaped pre-Running and retried until retries are exhausted. | First timeout is final. |
| `deadline` | Retries continue until the budget is exhausted **or** the deadline fires, whichever comes first. | Action terminates at the deadline. |

{{< variant flyte >}}
{{< markdown >}}
On open-source Flyte v2.0.60 or later, a
`max_queued_time` timeout that fires while the attempt is in **Waiting for
resources** is final, even with retries left: another attempt would wait for the same resources.
{{< /markdown >}}
{{< /variant >}}

The most useful pattern combines backoff-paced retries with an absolute deadline: keep retrying
a flaky dependency, but never spend more than a fixed total budget on it.

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/timeouts.py" fragment="retries-and-deadline" lang="python" >}}

Finally, configure Flyte and run:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/retries-and-timeouts/timeouts.py" fragment="run" lang="python" >}}

Together, these controls let your workflows absorb transient failures gracefully while
guaranteeing that broken or starved work is reaped on a schedule you choose rather than left to
run unbounded.

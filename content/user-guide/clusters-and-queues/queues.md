---
title: Managing queues
description: Create and manage the scheduling lanes that route workloads to a pool and enforce concurrency, resource caps, and priority.
icon: list-task
weight: 3
variants: -flyte +union
mermaid: true
---

# Managing queues

> [!NOTE] Requires the `flyteplugins-union` plugin
> The queue CLI commands and Python objects on this page are provided by the
> `flyteplugins-union` package. Install it with `pip install flyteplugins-union`.

A **queue** is a named scheduling lane. It does two jobs at once: it **routes**
work to a [cluster pool](./cluster-pools) (and, optionally, specific clusters
within it), and it **governs** that work with concurrency, depth, and priority
limits, and with caps on the CPU, memory, and GPUs its scheduled work may use.

This page covers creating and managing queues administratively, from either the
CLI or Python. For how workflow authors *target* a queue from task code, see
[Queues in Configure tasks](../tasks/task-configuration/queues). For sharing
clusters across teams with resource caps, and for choosing how a queue schedules
when capacity is tight, see
[Resource caps and scheduling](./resource-caps-and-scheduling).

## How a queue routes

A queue lives inside one **cluster pool** and routes work to one or more clusters
*within that pool*. By default (the `*` selector) it spreads across the pool's
healthy, `active` clusters; you can also pin it to specific clusters. It can never
reach a cluster in another pool: pools are isolation boundaries.

```mermaid
flowchart TD
    R(["Runs &amp; actions"])

    subgraph Pdef["Cluster pool: default"]
        direction TB
        QD["Queue: default<br/>selector: *"]
        CA["Cluster A"]
        CB["Cluster B"]
        QD --> CA
        QD --> CB
    end

    subgraph Pprod["Cluster pool: prod"]
        direction TB
        QP["Queue: prod-queue<br/>selector: *"]
        QG["Queue: gpu-queue<br/>pinned: Cluster C"]
        CC["Cluster C"]
        CD["Cluster D"]
        QP --> CC
        QP --> CD
        QG --> CC
    end

    R --> QD
    R --> QP
    R --> QG
```

Users submit to a **queue**, never to a pool or a cluster directly. Each queue sits
inside exactly one pool:

- **`default`** spreads across the eligible clusters in the `default` pool.
- **`prod-queue`** spreads across the eligible clusters in the `prod` pool.
- **`gpu-queue`** lives in the same `prod` pool but is pinned to a single cluster.

> [!NOTE] Routing skips unhealthy and non-active clusters
> A `*` selector does not mean *every* cluster in the pool — it means every
> cluster that is both **healthy** and **`active`** in its
> [lifecycle](./clusters#cluster-lifecycle), evaluated against the pool's
> current state. Pinned selectors are filtered the same way: an unhealthy
> cluster, or one that is `draining`, `drained`, or being deleted, receives no
> new work from *any* queue, wildcard or pinned.
> Say a pool holds two clusters and the second goes unhealthy:
> the queue routes new runs and actions to the first cluster only, and sends
> nothing to the second until it becomes healthy again. This governs the placement
> of new work; it does not move work that has already been dispatched. Check with
> `flyte get cluster <name>`, which reports each cluster's lifecycle state,
> health, and unhealthy reasons.

### Queues you get for free

You don't have to create a queue to have one. Two exist without any action on
your part:

- The org-wide **`default`** queue, in the `default` pool with the `*` selector.
  Anything that doesn't explicitly target a queue goes here. (If the `default`
  queue is [drained](#drain-and-reactivate-a-queue) or
  [deleted](#delete-a-queue), untargeted submissions are rejected until it is
  active again — a restored queue comes back `drained`, so after an undelete it
  must also be reactivated.)
- A **co-named queue** for every cluster: registering a cluster creates a queue
  with the *same name as the cluster*, in that cluster's pool, whose selector
  names that one cluster explicitly rather than using `*`. Register
  `prod-us-east-1` and you get a `prod-us-east-1` queue that routes only to
  `prod-us-east-1` — so any cluster can be targeted by name immediately, without
  setting up a queue for it. See
  [The co-named queue](./clusters#the-co-named-queue).

Both are ordinary queues: they show up in `flyte get queue` and take the same
settings and updates as queues you create yourself — with one exception. A
co-named queue's cluster selector and pool are managed by its cluster and cannot
be edited directly: the queue follows its cluster if the cluster is
[reassigned to another pool](./clusters#move-a-cluster-to-a-different-pool). It
also follows the cluster through drain, activate, and delete transitions, and
it cannot be activated on its own while its cluster is `draining` or `drained`
(see
[How the co-named queue follows its cluster](./clusters#how-the-co-named-queue-follows-its-cluster)).
The cluster and queue finish their transitions separately, so they may reach
their final states at slightly different times. Its other settings (concurrency,
depth, priority) stay editable like any queue's. Listings make the
distinction visible: cluster-managed queues are flagged in the `flyte get queue`
table (`cluster_managed`, exposed as `Queue.cluster_managed` in Python), and
`flyte update queue --edit` says so at the top of the edit buffer.

The selector (which clusters within the pool) is mutable and can be changed at
any time. The pool a queue lives in can only change once the queue is fully
**drained**: a pool move on an `active` or `draining` queue is rejected, because
moving a queue that still holds work would cross an isolation boundary. See
[Move work to another pool](#move-work-to-another-pool).

> [!NOTE] Queues are organization-scoped
> Every queue is visible to the whole organization; a queue cannot yet be scoped
> to a project or a domain. Some CLI and Python surfaces already expose `project`
> and `domain` parameters, but project/domain-scoped queue creation is not
> implemented yet and is rejected. Support is coming soon.

## Queue operations

Every queue operation is available from the CLI and from Python. The sections
below cover each one.

| Operation | CLI | Python |
|---|---|---|
| [Create a queue](#create-a-queue) | `flyte create queue NAME` | `Queue.create` |
| [Get one queue](#inspect-queues) | `flyte get queue NAME` | `Queue.get` |
| [List queues](#inspect-queues) | `flyte get queue` (`--state`, `--deleted`) | `Queue.listall` |
| [Change settings](#change-a-queues-settings) | `flyte update queue NAME --edit`, or flags such as `--max-accelerators` | `Queue.update` |
| [Drain or reactivate](#drain-and-reactivate-a-queue) | `flyte update queue NAME --drain` / `--activate` | `Queue.drain` / `Queue.activate` |
| [Delete](#delete-a-queue) | `flyte delete queue NAME` | `Queue.delete` |
| [Restore a deleted queue](#delete-a-queue) | `flyte undelete queue NAME` | `Queue.undelete` |
| [Watch usage](#inspect-queues) | `flyte get queue NAME --watch` | `Queue.details`, `Queue.watch` |
| [Watch every queue](./resource-caps-and-scheduling#see-how-much-of-a-cap-is-in-use) | `flyte get queue --watch` (`--pool`) | `Queue.watch_pool` |

The resource cap flags of `flyte create queue` and `flyte update queue` are:

| Flag | Python | What it does |
|---|---|---|
| `--max-resources NAME=QUANTITY` | `max_resources={...}` | Caps `cpu`, `memory`, or `ephemeral_storage`. Repeat for each resource. |
| `--clear-max-resources` | `max_resources={}` | Removes the resource caps (update only). |
| `--max-accelerators DEVICE=N` | `max_accelerators={...}` | Caps one device type, such as `H100=10`, `V6E=10`, or `A100/1g.5gb=4`, or with `nvidia_gpu=8` the GPUs requested without a device type. Repeat for each entry. |
| `--clear-max-accelerators` | `max_accelerators={}` | Removes the accelerator caps (update only). |
| `--scheduling` | `scheduling=` | `strict_fifo` or `greedy_capacity`. |

See [Resource caps and scheduling](./resource-caps-and-scheduling) for how
these caps work.

## Create a queue

`run_concurrency` and `action_concurrency` are required; everything else has a
sensible default. With no cluster selector, a queue spreads work across **all**
healthy clusters in its pool. The name `default` is reserved, and a queue cannot
share a name with a cluster — every cluster already owns its
[co-named queue](./clusters#the-co-named-queue) — or with a soft-deleted queue,
whose name stays reserved until it is [undeleted](#delete-a-queue).

{{< tabs "create-queue" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
flyte create queue my-queue \
  --run-concurrency 100 \
  --action-concurrency 1000
```

Create a higher-priority queue in a specific pool:

```bash
flyte create queue gpu-queue \
  --cluster-pool prod \
  --cluster prod-us-east-1 \
  --run-concurrency 50 \
  --action-concurrency 500 \
  --depth 5000 \
  --priority max
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
from flyteplugins.union.remote import Queue

queue = Queue.create(
    "my-queue",
    run_concurrency=100,
    action_concurrency=1000,
)

print(queue.to_dict())
```

Create a higher-priority queue in a specific pool:

```python
queue = Queue.create(
    "gpu-queue",
    cluster_pool="prod",
    clusters=["prod-us-east-1"],
    run_concurrency=50,
    action_concurrency=500,
    depth=5000,
    priority="max",
)
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "Console" >}}
{{< markdown >}}

In the console, go to **Settings → Queues** and click **New Queue**. Fill in the
**New queue** form and click **Create queue**. The fields map to the same settings
the CLI and Python expose:

![The New queue form in the console](../../_static/images/user-guide/cluster-workload-management/queues/queues-new-form.png)

| Form field | Setting |
|---|---|
| **Name** | the queue name |
| **Priority** | `priority` (shown as Low / Medium / High, see below) |
| **Cluster pool** | `cluster_pool` / `--cluster-pool` |
| **Clusters** | `clusters` / `--cluster` ("All available clusters (default behavior)" routes to every cluster in the pool) |
| **Depth** | `depth` / `--depth` |
| **Run concurrency** | `run_concurrency` / `--run-concurrency` |
| **Action concurrency** | `action_concurrency` / `--action-concurrency` |

The console labels priority **Low**, **Medium**, and **High**; these are the same
levels the CLI and Python call `min`, `medium`, and `max`.

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

> [!NOTE] Queues are bound to a cluster pool
> Every queue is bound to a cluster pool, chosen at creation time with
> `cluster_pool` in Python or `--cluster-pool` in the CLI. If you omit it, the
> queue is bound to the `default` cluster pool.

### What each setting controls

| Python | CLI | Default | What it controls |
|---|---|---|---|
| `cluster_pool` | `--cluster-pool` | `default` pool | The pool this queue lives in. A queue can only route to clusters in its own pool. |
| `clusters` | `--cluster` | `["*"]` (all clusters in the pool) | Pins the queue to one or more clusters in the pool. `*` means all `active`, healthy clusters in the pool (see [Wildcard routing](#how-a-queue-routes)) and must be the only entry if used. |
| `run_concurrency` | `--run-concurrency` | Required | Maximum number of *runs* active on the queue at once. Children of an active run aren't counted. Use this to stop a job from overlapping with a previous invocation of itself. `0` means no limit. |
| `action_concurrency` | `--action-concurrency` | Required | Maximum number of *actions* (tasks) running at once. A value of 1 serializes the queue, and higher values bound the burst rate. `0` means no limit. |
| `depth` | `--depth` | `10000` | Total in-flight plus waiting items the queue will hold. `0` means no limit. |
| `priority` | `--priority` | `medium` | `min`, `medium`, or `max`. Among queues contending for the same pool's capacity, higher-priority work is scheduled first. Priority controls ordering, not preemption. |
| `max_resources` | `--max-resources` | No cap | Caps the CPU, memory, and ephemeral storage requested by the queue's in-flight actions, across every cluster the queue routes to. |
| `max_accelerators` | `--max-accelerators` | No cap | Caps the queue's in-flight GPUs and other accelerators per device type, and with `nvidia_gpu` the GPUs requested without a device type. Repeat the flag for each entry. |
| `scheduling` | `--scheduling` | `strict_fifo` | `strict_fifo` or `greedy_capacity`. Decides whether the queue waits or moves on when the next action in line does not fit. The `default` queue and co-named queues start with no policy (`unspecified`) and order actions by project and domain, round-robin. |

Under the hood the priority levels map to enum values 1, 50, and 100; use `max`
for a priority higher than 50.

`max_resources`, `max_accelerators`, and `scheduling` are covered in
[Resource caps and scheduling](./resource-caps-and-scheduling).

## Inspect queues

{{< tabs "inspect-queue" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
# List all queues
flyte get queue

# List live queues in one state: active, draining, drained, or deleting
flyte get queue --state draining

# Inspect one queue's settings and status
flyte get queue gpu-queue

# Stream live metrics — runs in-flight, actions in-flight, queue depth
flyte get queue gpu-queue --watch

# List soft-deleted queues (hidden from the plain listing)
flyte get queue --deleted
```

`--watch` renders live progress bars for run concurrency, action concurrency, and
depth, plus one for each
[resource cap](./resource-caps-and-scheduling#see-how-much-of-a-cap-is-in-use),
so you can see a queue filling up or draining in real time. Metrics are
available while a queue is `active`, `draining`, `drained`, or `deleting`.
Watching a `draining` queue shows work finishing normally; watching a `deleting`
queue shows its cleanup progress. A [deleted](#delete-a-queue) queue cannot be
watched until you restore it.

Fetching a queue **by name** works even after it has been
[deleted](#delete-a-queue): `flyte get queue <name>` returns the soft-deleted
queue carrying its deletion time instead of failing, so a queue that an old run
once targeted stays inspectable. Only the listing hides deleted queues, unless
you pass `--deleted`; `--state deleted` without `--deleted` returns nothing for
the same reason.

{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
from flyteplugins.union.remote import Queue

for queue in Queue.listall(limit=100):
    print(queue.name, queue.status, queue.priority, queue.cluster_pool, queue.clusters)

# Narrow the live listing to one lifecycle state: "active", "draining",
# "drained", or "deleting"
for queue in Queue.listall(state="draining"):
    print(queue.name)

# Deleted queues are hidden from the listing unless you ask for them
for queue in Queue.listall(deleted=True):
    print(queue.name)

queue = Queue.get("gpu-queue")
print(queue.to_dict())
```

`Queue.get` works even on a [deleted](#delete-a-queue) queue: it returns the
soft-deleted queue carrying its deletion time instead of failing, while
`Queue.listall` hides deleted queues.

```python
metrics = Queue.details("gpu-queue")
print(metrics)
```

To stream metrics:

```python
for metrics in Queue.watch("gpu-queue"):
    print(metrics)
```

`Queue.details` and `Queue.watch` work on live queues, including `draining`,
`drained`, and `deleting` queues. Unlike `Queue.get`, neither works on a
[deleted](#delete-a-queue) queue.

{{< /markdown >}}
{{< /tab >}}
{{< tab "Console" >}}
{{< markdown >}}

Go to **Settings → Queues** to see all your queues.

![The console Queues list, grouped by cluster pool](../../_static/images/user-guide/cluster-workload-management/queues/queues-list.png)

Queues are grouped by cluster pool (the **View by Pool** toggle), and each row
shows its status, priority, and live **Depth**, **Runs**, and **Actions** counts
against the queue's limits. Use the **Status** filter or the search box to narrow the list.

Click a queue to open its detail view, which has four tabs: **Overview**,
**Actions**, **Usage**, and **Settings**.

**Overview** shows the queue's live state: its cluster pool, the clusters it is
connected to and their CPU, GPU, and memory capacity, and live counts against the
queue's limits:

- **Queue depth (actions)**: every admitted action the queue is still processing, whether
  waiting, in flight, or finishing up. This is what counts against `depth`.
- **Actions waiting**: the subset of actions not yet dispatched to a worker.
- **Runs in flight** and **Actions in flight**, against `run_concurrency` and
  `action_concurrency`.

Some Consoles label the first two counts **Total depth** and **Waiting**.

When the action at the head of a `strict_fifo` queue is waiting for resources,
**Overview** shows a banner saying how long it has waited and whether the
queue's cap or cluster capacity is holding it, with links to its run and to the
queue's settings. The queue list marks that queue with a badge.

**Actions** lists the queue's pending and
in-flight task actions across all runs, refreshing every 15 seconds. Each row shows the action, its phase, its run, its
project and domain, and its **Time in Queue**: how long it waited from entering
the queue until a worker picked it up. The time keeps counting while the action is
still waiting and stops at worker assignment, so later resource waits and
initialization don't count. It shows `—` when the enqueue or assignment time
wasn't recorded. An action shown as **Assigned** has been picked up by a worker
but hasn't reported an execution phase yet. Use the search box to filter by action
name, run, project, or domain. From a row's menu you can open the action, its run,
or its project, copy the action or run ID, or abort the action or its whole run.
Seeing this tab requires the `view_flyte_executions` action in the queue's scope,
and aborting requires `create_flyte_executions` in the action's project (see
[User management](../user-management)).

In a run's details, the **Queue** pill shows the queue the selected task action
was routed to, including a queue set on that task that overrides the run's
default. Click it to open that queue's detail view.

**Usage** gives ready-to-copy snippets for routing work to this queue, at run level
and per task, with the queue's name already filled in. These are the same routing
methods described in [Queues in Configure tasks](../tasks/task-configuration/queues).

**Settings** lists the queue's current configuration: its pool, connected clusters,
and scope, plus its priority, depth, and run and action concurrency limits.

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

## Change a queue's settings

You can update limits, priority, or cluster pinning. The update API
replaces the full queue spec; the Python wrapper handles this by reading the
current queue first, changing only the fields you pass, and writing the complete
spec back. Resource caps and the scheduling policy can also be changed with
dedicated flags, without opening an editor; see
[Set caps on a queue](./resource-caps-and-scheduling#set-caps-on-a-queue).

{{< tabs "update-queue" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
flyte update queue gpu-queue --edit
```

This opens the queue in your `$EDITOR` so you can adjust the mutable settings.
{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
from flyteplugins.union.remote import Queue

Queue.update(
    "gpu-queue",
    run_concurrency=75,
    action_concurrency=750,
    priority="max",
    clusters=["prod-us-east-1"],
)
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

Changing the **cluster selector within the same pool** (which clusters the queue
pins to) takes effect immediately because every cluster in the pool shares the
same data plane.

Changing the queue's **pool** (`cluster_pool` in the YAML or Python) is allowed
only when the queue is [drained](#drain-and-reactivate-a-queue), the destination
pool exists, and every cluster in the queue's selector is a member of the
destination pool — see [Move work to another pool](#move-work-to-another-pool).
A cluster's [co-named queue](./clusters#the-co-named-queue) rejects selector and
pool changes entirely: those are managed by its cluster. A soft-deleted queue
cannot be updated at all; [undelete it](#delete-a-queue) first.

## Queue lifecycle

A queue is in one of five lifecycle states. The `drain`, `activate`, `delete`,
and `undelete` transitions are requested by you; the moves into `drained` and
`deleted` are made by the system once it confirms the queue holds nothing.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> active: create
    active --> deleting: cluster deleted (co-named queue only)
    draining --> deleting: delete
    deleting --> deleted: cleanup done (system)
    active --> draining: drain
    draining --> active: activate
    draining --> drained: no work left (system)
    drained --> active: activate
    drained --> deleted: delete
    deleted --> drained: undelete
```

- **`active`**: accepting new submissions.
- **`draining`**: no new submissions; work already admitted to the queue,
  waiting or in flight, keeps being scheduled, but a run can't start new child
  tasks on the queue (see [Drain and reactivate a queue](#drain-and-reactivate-a-queue)).
  The system moves the queue to `drained` once it confirms the queue holds no run
  or cleanup work.
- **`drained`**: confirmed empty. The queue stays `drained`, rejecting new
  submissions, until you activate it. It is the only state from which a delete
  completes in one step, the only state in which the queue can change pools,
  and the state a restored queue comes back in.
- **`deleting`**: deletion requested while the queue may still hold work. The
  system aborts the queue's remaining run work, waits for cleanup work, and
  then moves the queue to `deleted`. The queue stays listed meanwhile.
- **`deleted`**: soft-deleted. Hidden from listings and never scheduled on; the
  name stays reserved and `flyte get queue <name>` still returns it.

What each operation does from each state:

| Current state | `--drain` | `--activate` | `flyte delete queue` | `flyte undelete queue` | Pool change |
|---|---|---|---|---|---|
| `active` | → `draining` | no change | rejected (drain first) | rejected | rejected |
| `draining` | no change | → `active` | → `deleting` | rejected | rejected |
| `drained` | rejected (already drained) | → `active` | → `deleted` | rejected | allowed |
| `deleting` | rejected | rejected | rejected | rejected | rejected |
| `deleted` | rejected | rejected | rejected | → `drained` | rejected |

A cluster's co-named queue is the one exception in the `--activate` column:
while its cluster is `draining` or `drained`, the queue cannot be activated on
its own. Activating the cluster activates it.

Three rules follow from the table:

- **Deleting a queue is a safe archive operation.** A queue must always be
  drained before it can be deleted: there is no path from `active` into
  deletion that you can request on a queue, so deleting a queue that is
  accepting work always takes two calls, a drain and then a delete. A single
  misdirected command can never take a serving queue away, and the delete
  itself only archives the record. The one indirect path is
  [deleting a cluster](./clusters#delete-a-cluster), which takes the cluster's
  co-named queue into deletion whatever state it is in; that path is only as
  safe as the cluster delete that triggers it.
- Deletion cannot be canceled: a `deleting` queue can only become `deleted`,
  and only then can it be undeleted.
- `drained` and `deleted` are never requested directly; the system transitions
  into them once it has confirmed the queue holds nothing.

Draining a cluster drains its co-named queue and activating the cluster
activates it; see
[How the co-named queue follows its cluster](./clusters#how-the-co-named-queue-follows-its-cluster).

## Drain and reactivate a queue

**Draining** takes a queue out of rotation without losing the work it holds.
The queue stops admitting new submissions. Work already admitted, whether
waiting or in flight, keeps being scheduled. Once
nothing is left, the queue settles into the `drained` state and stays there
until you activate it. Use it before maintenance, deletion, or as part of
[moving work to another pool](#move-work-to-another-pool).

{{< tabs "drain-queue" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
flyte update queue gpu-queue --drain      # stop new submissions; let admitted work finish
flyte update queue gpu-queue --activate   # put the queue back in rotation
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
from flyteplugins.union.remote import Queue

Queue.drain("gpu-queue")     # stop new submissions; let admitted work finish
Queue.activate("gpu-queue")  # put the queue back in rotation
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "Console" >}}
{{< markdown >}}

Go to **Settings → Queues** and open the queue's menu, either from its row in
the list or on its detail page. Choose **Drain Queue** to start draining. While
the queue is `draining` or `drained`, the menu offers **Activate Queue** in its
place.

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

Draining aborts nothing. To clear a backlog of waiting work, abort the actions
or their runs from the queue's **Actions** tab in the console, or
[delete](#delete-a-queue) the draining queue, which fails the work still on it.

Draining rejects new actions as well as new runs. A child task that names no
queue runs in its run's queue, so a run on a draining queue can't start new
child tasks there: each one is rejected and ends aborted. Drain a queue whose
runs fan out only once those runs have started their child tasks, or route the
child tasks to another queue.

To see where things stand across the organization, filter listings by state:
`flyte get queue --state draining` shows the queues still finishing admitted
work, `--state drained` the ones that are done, and `--state deleting` the ones
being removed.

An active queue must start draining before it can be [deleted](#delete-a-queue),
but you do not have to wait for `drained`: deleting a `draining` queue begins its
cleanup immediately. A [pool move](#move-work-to-another-pool) does require the
queue to be fully `drained`. Deleting a cluster automatically takes its co-named
queue into deletion, whatever state that queue is in.

Any queue can be drained, including the `default` queue and a queue configured
as the default run queue (`run.default_queue`) in your organization's settings
at any scope. Draining is how you stop new work from landing on it, and the
prerequisite for [deleting it](#delete-a-queue). A draining or drained queue still resolves
as the default: runs that land on it are rejected with an error saying the
queue is not accepting work. Only [deleting](#delete-a-queue) a queue
referenced in settings is refused.

## Delete a queue

A queue must be draining or drained before it is deleted: an `active` queue is
rejected, so start draining it first. This is what makes deleting a queue a
safe archive operation, in contrast to
[deleting a cluster](./clusters#delete-a-cluster), which can interrupt work.
Once the queue is draining you can choose whether to wait:

- Deleting a `draining` queue moves it to `deleting`. Queued and running
  actions on it are failed rather than finished, as a final attempt that is not
  retried; cleanup work is left to run. The system moves the queue to `deleted`
  once nothing remains on it.
- Deleting a `drained` queue moves it directly to `deleted`, because the system
  has already confirmed that no work or cleanup remains.

Deletion cannot be canceled. A `deleting` queue rejects every further request:
it cannot be drained, activated, deleted again, or undeleted. Wait until it
becomes `deleted` before undeleting it.

A queue referenced as the default run queue (`run.default_queue`) in settings at
any scope can be drained but not deleted: update or unset those settings first.
A cluster's [co-named queue](./clusters#the-co-named-queue) can be deleted on its
own while the cluster lives. Deleting the cluster also deletes its co-named queue
and is the only operation that can take that queue directly from `active` to
`deleting`; that cascade does not apply the `run.default_queue` check, so a
co-named queue used as a default run queue goes away with its cluster.

The `default` queue is no exception: drain it, then delete it, like any other
queue — deleting it is also how the `default` pool is emptied of live queues so
that [the pool itself can be deleted](./cluster-pools#delete-a-pool). While the
`default` queue is deleted, submissions that name no queue and have no
`run.default_queue` setting to fall back on are rejected at creation. Nothing
re-creates it implicitly; `flyte undelete queue default` brings it back.

{{< tabs "delete-queue" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
flyte delete queue gpu-queue
flyte delete queue gpu-queue --yes   # skip the confirmation prompt

# List deleted queues, restore one
flyte get queue --deleted
flyte undelete queue gpu-queue
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
from flyteplugins.union.remote import Queue

queue = Queue.delete("gpu-queue")
print(queue.status)           # deleting or deleted
Queue.undelete("gpu-queue")   # restore a deleted queue
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

A `deleting` queue remains visible in normal listings while cleanup runs, and it
can still be inspected or watched. Once `deleted`, it is soft-deleted: it
disappears from normal listings and is no longer scheduled on, but its name stays
reserved. Fetching it by name still works — `flyte get queue <name>` and
`Queue.get` return the queue with its deletion time. Use
`flyte get queue --deleted` to list deleted queues.

Restore it with `flyte undelete queue <name>`. The queue's pool and pinned
clusters must still be live. A cluster's co-named queue undeletes like any other
queue while its cluster is live; while the cluster is deleted, the undelete is
refused and [undeleting the cluster](./clusters#delete-a-cluster) brings the
queue back with it. The restored queue comes back `drained`; reactivate it to
resume routing.

## Move work to another pool

Moving work to a different **pool** crosses an isolation boundary. In-flight runs
have already landed their data, containers, code, and secrets in the old pool's
data plane, and a different pool's clusters cannot read them. So work in flight
never moves: the migration is always drain-first, in one of two shapes.

**Move the queue itself.** A queue can change pools once it holds no work:

1. [Drain](#drain-and-reactivate-a-queue) the queue and wait for it to reach the
   `drained` state.
2. Update the queue's pool — `flyte update queue <name> --edit` and change
   `cluster_pool` in the YAML, or `Queue.update(name, cluster_pool=...)` — and
   set its cluster selector to clusters that are members of the destination pool
   (or `*`).
3. [Reactivate](#drain-and-reactivate-a-queue) the queue.

Anything targeting the queue by name follows it to the new pool. New submissions
made while it is drained are rejected, so coordinate the window with the queue's
users.

**Replace the queue.** Alternatively, keep the old queue's pool binding and
shift traffic over:

1. Create a new queue in the destination pool.
2. Update workflows, launch plans, triggers, or run overrides to target the new
   queue.
3. [Drain](#drain-and-reactivate-a-queue) the old queue to shut out straggler
   submissions and let admitted work finish.
4. [Delete](#delete-a-queue) the drained queue, or leave it idle — an idle queue
   costs nothing.

> [!NOTE] Queue overrides stay within a pool
> A task can override its queue at runtime
> ([`task.override(queue=...)`](../tasks/task-configuration/queues#overriding-a-queue-at-runtime)),
> but only to another queue in the **same pool** as the run's original queue. A
> cross-pool override is rejected, for the same data plane reason that moving
> work between pools requires a drain-and-replace migration.

## See also

- [Queues in Configure tasks](../tasks/task-configuration/queues): routing work to a
  queue from task code, triggers, and per-run context.
- [Resource caps and scheduling](./resource-caps-and-scheduling): cap the
  resources a queue's scheduled work may use and choose its scheduling policy.
- [Cluster pools](./cluster-pools) and [Clusters](./clusters): the routing
  targets a queue points at.

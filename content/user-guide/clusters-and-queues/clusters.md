---
title: Clusters
description: Register execution clusters into a pool, inspect their state, capacity, and bound queues, and read their component config and system logs.
icon: cloud
weight: 2
variants: -flyte +union
mermaid: true
---

# Clusters

> [!NOTE] Requires the `flyteplugins-union` plugin
> The cluster CLI commands and Python objects on this page are provided by the
> `flyteplugins-union` package. Install it with `pip install flyteplugins-union`.

A **cluster** is an execution cluster registered with {{< key product_name >}}.
Every cluster subscribes to exactly one [cluster pool](./cluster-pools), which
determines the data plane configuration (object store, secret store, container
registry) the cluster uses.

Creating a cluster record registers the cluster in the control plane. It does not
install Kubernetes resources or deploy the data plane itself. For Self-Managed
deployments, first provision and install the data plane using the appropriate
[Self-Managed deployment](../../deployment/selfmanaged/_index) guide, then use
the commands or Python calls here to manage the control-plane record.

## Register a cluster

If you omit the pool, the cluster is registered into the `default` pool. To use a
custom pool, create that pool first. One edge case: if the `default` pool has
been [deleted](./cluster-pools#delete-a-pool), registering without a pool is
rejected rather than falling back to it — name a pool explicitly, or undelete
`default`.

{{< tabs "register-cluster" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
# Register in the default pool.
flyte create cluster my-cluster

# Register in a specific pool.
flyte create cluster prod-us-east-1 --pool prod
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
from flyteplugins.union.remote import Cluster

# Register in the default pool.
Cluster.create("my-cluster")

# Register in a specific pool.
Cluster.create("prod-us-east-1", cluster_pool_name="prod")
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

Registration itself does not validate the cluster against the pool: any cluster
is allowed to join. Validation happens asynchronously, once the cluster starts
reporting its real object store, secret store, and container registry to the
control plane. The control plane compares each reported value against the pool's
config. It records a mismatch as a `cluster_pool_config` entry, with health
`UNHEALTHY`, in the cluster's monitoring info. The cluster's overall health and
unhealthy reasons do not change, so queues keep
[routing](./queues#how-a-queue-routes) new work to it. See
[How a pool's config is enforced](./cluster-pools#how-a-pools-config-is-enforced)
for the full mechanism.

After registering into a custom pool, check for a mismatch in
`Cluster.get("<name>").monitoring_info`. `flyte get cluster <name>` does not
show monitoring info.

The name `default` is reserved and cannot be used for a cluster (it collides
with the org-wide `default` queue), and a cluster cannot share a name with an
existing queue — registration creates a queue named after the cluster, described
next.

### The co-named queue

Registering a cluster also creates an implicit **co-named queue**: a queue with
the same name as the cluster, in the cluster's pool, whose selector names that
one cluster explicitly — not the `*` wildcard. So `flyte create cluster
prod-us-east-1` also gives you a `prod-us-east-1` queue that routes only to
`prod-us-east-1`, and every cluster can be targeted by name from day one, with no
queue setup:

```python
flyte.with_runcontext(queue="prod-us-east-1").run(main)
```

Registration additionally ensures the org-wide `default` queue exists — unless
that queue has been deliberately [deleted](./queues#delete-a-queue): nothing
re-creates a soft-deleted `default` queue (or pool) implicitly; `flyte undelete`
is the only way back. The `default` queue lives in the `default` pool with the
`*` selector, so it routes to every healthy, `active` cluster in the `default`
pool: a cluster registered there joins it automatically, while a cluster in any
other pool never does.

Both are ordinary queues — they appear in `flyte get queue` (a co-named queue is
flagged there as **cluster-managed**), carry the same
concurrency, depth, and priority settings as any other, and are managed
the same way on the [Managing queues](./queues) page. What sets the co-named
queue apart is that its cluster selector and pool are managed by its cluster and
cannot be edited directly: it follows its cluster if the cluster is
[reassigned to another pool](#move-a-cluster-to-a-different-pool). It also
follows the cluster through the [lifecycle](#cluster-lifecycle): draining the
cluster drains it, activating the cluster activates it, and deleting the cluster
deletes it. A co-named queue that was deleted on its own stays deleted, and while
its cluster is `draining` or `drained` the queue cannot be activated on its own.
The system confirms the cluster and queue transitions separately, so they may
finish at slightly different times. See
[How the co-named queue follows its cluster](#how-the-co-named-queue-follows-its-cluster).

## Inspect clusters

{{< tabs "inspect-cluster" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
# List all clusters with their lifecycle state, health, and capacity
flyte get cluster

# Inspect one cluster — cloud config, state, capacity, and bound queues
flyte get cluster prod-us-east-1

# Cap the number of results
flyte get cluster --limit 50
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
from flyteplugins.union.remote import Cluster

for cluster in Cluster.listall(limit=100):
    print(cluster.name, cluster.pool, cluster.drain_state, cluster.health, cluster.capacity)

cluster = Cluster.get("prod-us-east-1")
print(cluster.name)
print(cluster.pool)
print(cluster.drain_state)
print(cluster.queues)
print(cluster.health, cluster.unhealthy_reasons)
print(cluster.monitoring_info)
print(cluster.capacity)
print(cluster.config_drift)
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

The cluster's [lifecycle state](#cluster-lifecycle) is the
`drain_status.overall_state` field of the API response, which carries
`CLUSTER_STATE_ACTIVE`, `CLUSTER_STATE_DRAINING`, `CLUSTER_STATE_DRAINED`,
`CLUSTER_STATE_DELETING`, or `CLUSTER_STATE_DELETED`. The CLI shows it
lowercased in the `Drain` column and Python exposes it the same way as
`Cluster.drain_state`; the rest of this page uses the lowercase names. This is
the state that `--drain`,
`--activate`, `delete`, and `undelete` move, and the one to check before any
maintenance on the cluster.

The detailed view additionally shows the per-workload drain progress for runs
and apps, available capacity, and the queues bound to the cluster.

Fetching a cluster **by name** works in every lifecycle state, `deleted`
included: `flyte get cluster <name>` and `Cluster.get` return a soft-deleted
cluster with its deletion time (a `deleted at` row in the detailed view), so the
record stays inspectable after deletion. Only the listing hides deleted
clusters; `flyte get cluster --deleted` or `Cluster.listall(deleted=True)`
lists them instead, which is how you find one to undelete. A `deleting` cluster
is still live and appears in the normal listing.

To see which data plane version a cluster runs, go to **Settings → Clusters** in
the console. The **Version** column shows the cluster's chart version, or its
operator version when the chart doesn't report a release version. Where the
cluster reports more than one of its chart, operator, and Kubernetes versions,
hover over or focus the version to see them. The
control plane version is under **Help → System** in the console's navigation
sidebar.

## Cluster lifecycle

A cluster is in one of five lifecycle states. The `drain`, `activate`, `delete`,
and `undelete` transitions are requested by you; the moves into `drained` and
`deleted` are made by the system once it confirms the cluster holds no more
work.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> active: register
    active --> deleting: delete
    draining --> deleting: delete
    deleting --> deleted: cleanup done (system)
    active --> draining: drain
    draining --> active: activate
    draining --> drained: no runs left (system)
    drained --> active: activate
    drained --> deleted: delete
    deleted --> drained: undelete
```

- **`active`**: accepting new work. Every cluster starts here.
- **`draining`**: no new work; runs already on the cluster keep going. The
  system moves the cluster to `drained` once it confirms that no run or
  cleanup work remains on it.
- **`drained`**: confirmed idle. The only state from which a delete completes
  in one step, and the state a restored cluster comes back in.
- **`deleting`**: deletion requested while the cluster may still hold work. The
  system disconnects the cluster's workers, drops the cleanup work assigned to
  it, and fails the runs on it recoverably, so the retry path can place them on
  another eligible cluster. Runs that reached this cluster through its co-named
  queue are the exception: that queue enters `deleting` too, and its work fails
  for good. It then moves the cluster to `deleted`.
- **`deleted`**: soft-deleted. The record and name are kept; the cluster is
  hidden from listings and refuses heartbeats and status reports.

What each operation does from each state:

| Current state | `--drain` | `--activate` | `flyte delete cluster` | `flyte undelete cluster` |
|---|---|---|---|---|
| `active` | → `draining` | no change | → `deleting` | rejected |
| `draining` | no change | → `active` | → `deleting` | rejected |
| `drained` | rejected (already drained) | → `active` | → `deleted` | rejected |
| `deleting` | rejected | rejected | rejected | rejected |
| `deleted` | rejected | rejected | rejected | → `drained` |

Three rules follow from the table:

- **Deleting a cluster is safe only from `drained`.** Unlike a queue, a cluster
  can be deleted from `active` or `draining`, and that path does not wait for
  work: actions on the cluster are failed and retried elsewhere only while
  they have retries left, and work that arrived through the co-named queue
  fails permanently. A drain followed by a delete is the safe sequence,
  because the system has confirmed the cluster is idle before anything is torn
  down.
- Deletion cannot be canceled: once a cluster is `deleting`, the only way
  forward is `deleted`, and only then can it be undeleted.
- `drained` and `deleted` are never requested directly; the system transitions
  into them.

### How the co-named queue follows its cluster

The cluster's [co-named queue](#the-co-named-queue) moves with the cluster in
the same transaction:

| Cluster operation | Queue `active` | Queue `draining` | Queue `drained` | Queue `deleted` |
|---|---|---|---|---|
| drain | → `draining` | unchanged | unchanged | unchanged |
| activate | unchanged | → `active` | → `active` | unchanged |
| delete | → `deleting` | → `deleting` | → `deleted` | unchanged |
| undelete | — | — | — | → `drained` |

A queue that is already `deleting` is left alone by every cluster operation,
undelete included: it finishes deleting on its own, and once it is `deleted`
you can restore it with `flyte undelete queue`. The system confirms the queue's
`drained` and `deleted` transitions separately from the cluster's, so the two
can finish in either order.

The queue also has restrictions of its own while it is cluster-managed: it
cannot be activated on its own while its cluster is `draining` or `drained`
(`flyte update queue <name> --activate` is rejected), and it cannot be
undeleted on its own while its cluster is deleted. To keep a cluster from
receiving work through its own queue while the cluster stays active, drain and
then [delete the queue](./queues#delete-a-queue); activating the cluster does
not bring a deleted queue back.

## Drain and reactivate a cluster

Draining is the graceful way to take a cluster out of service: it stops new work
from reaching the cluster while runs already there finish. A `draining` cluster
drops out of every queue's routing, wildcard queues included. The cluster
becomes `drained` once the system confirms that no run or cleanup work remains.
You can reactivate it at any point while it is `draining` or after it is
`drained`; reactivation resets the drain progress.

A drain request is **rejected** while either of these holds:

- **An app is assigned to the cluster.** Apps have no drain step, so
  [stop or reassign them](../apps/serve-and-deploy-apps/_index) first. The error
  names the blocking apps.
- **Another live queue explicitly names the cluster** in its selector. Remove
  the cluster from that queue first. The error names the blocking queues.
  Wildcard (`*`) queues never block a drain.

Draining a cluster also drains its co-named queue, and reactivating the cluster
reactivates that queue; see
[How the co-named queue follows its cluster](#how-the-co-named-queue-follows-its-cluster).

{{< tabs "drain-cluster" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
flyte update cluster prod-us-east-1 --drain
flyte get cluster prod-us-east-1              # wait for drain: drained
flyte update cluster prod-us-east-1 --activate
```

`flyte update cluster` takes exactly one of `--drain`, `--activate`, or
`--pool`.

{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
import time

from flyteplugins.union.remote import Cluster

cluster = Cluster.drain("prod-us-east-1")
print(cluster.drain_state)                 # draining

# Poll until the system confirms the cluster is idle.
while Cluster.get("prod-us-east-1").drain_state != "drained":
    time.sleep(10)

Cluster.activate("prod-us-east-1")
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

A `deleting` or `deleted` cluster cannot be drained or activated. To remove a
cluster without waiting for its work to finish, [delete it](#delete-a-cluster).

## Move a cluster to a different pool

A cluster can be reassigned to another pool in place, without deleting and
re-registering it. The precondition that shapes the workflow is that the
cluster's [co-named queue](#the-co-named-queue) must be `drained`, because that queue
moves to the new pool with the cluster and a queue can only change pools when
it holds no work. The move does not check the cluster's own lifecycle state, so
the recommended way to satisfy the precondition is to
[drain the cluster](#drain-and-reactivate-a-cluster): that drains the co-named
queue and additionally guarantees that no runs remain on the cluster. The move
leaves the lifecycle state untouched, so a drained cluster stays `drained`
afterwards and you can verify its new pool configuration before reactivating it.

> [!WARNING] A pool move changes the cluster's data plane
> The destination pool can use a different object store, secret store, and
> container registry. Make the required data, images, and secrets available in
> that data plane before moving the cluster.

{{< tabs "move-cluster" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
flyte update cluster prod-us-east-1 --pool prod
flyte update cluster prod-us-east-1 --pool prod --yes   # skip the confirmation prompt
```

Without `--yes`, the CLI warns that the operation is unsafe and asks you to
confirm.

{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
from flyteplugins.union.remote import Cluster

Cluster.update("prod-us-east-1", cluster_pool_name="prod")
```

There is no confirmation prompt on this path.

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

The destination pool must already exist — the move never creates one — and must
differ from the cluster's current pool.

### Before you move a cluster

1. **Repoint other queues.** Any live queue other than the
   [co-named queue](#the-co-named-queue) that explicitly names the cluster must
   have it removed from its selector. Such a queue blocks both the cluster drain
   and the pool move. Wildcard (`*`) queues do not block either operation.
   `flyte get cluster <name>` lists the queues bound to the cluster. A
   soft-deleted queue that names the cluster does not block the move either;
   the cluster is dropped from its selector, because a deleted queue cannot
   follow the cluster into the new pool, so that the queue stays restorable.
2. **Stop apps and check for v1 executions.** A cluster does not only serve
   runs. [Apps](../apps/serve-and-deploy-apps/_index) assigned to the cluster
   block the drain: the drain request is rejected and names them, so stop or
   reassign them first. Legacy v1 executions, which {{< key product_name >}}
   still supports today, are **not** tracked by the drain and do not block
   anything. Confirm out-of-band that none are running before continuing.
3. **Drain the cluster.** Run `flyte update cluster <name> --drain`. This also
   drains its co-named queue. Wait until `flyte get cluster <name>` reports the
   cluster as `drained` and `flyte get queue <name>` reports the queue as
   `drained`. The move is rejected while the queue is still `draining`.
4. **Make sure the configs match.** The destination pool's config must match
   what the cluster reports. The control plane does not enforce this: a
   mismatch does not make the cluster unhealthy, so once activated it receives
   work like any other member of the pool — see below.

After the move, confirm the cluster is healthy and has no `cluster_pool_config`
entry in its monitoring info, then run `flyte update cluster <name> --activate`.
Its co-named queue is activated with it.

### If the configs don't match after the move

Pool config is validated asynchronously against what the cluster reports (see
[How a pool's config is enforced](./cluster-pools#how-a-pools-config-is-enforced)),
so a mismatch surfaces only after the move, on the cluster's next status report.
It appears as a `cluster_pool_config` entry in
`Cluster.get("<name>").monitoring_info`, and on the cluster's page in the console
under **Cluster Pool Config**. The health and unhealthy reasons that
`flyte get cluster <name>` shows are unaffected, and
[queues](./queues#how-a-queue-routes) keep routing new work to it once it is
active. Fix whichever side is wrong:

- **The cluster's config**: the reported values come from the deployed data
  plane, so change them where that deployment is defined (Terraform, Helm values,
  and so on) and redeploy the cluster. The control plane picks up the new values
  on the cluster's next status report.
- **The pool's config**: run `flyte update cluster-pool <pool>`, which opens the
  pool in your `$EDITOR`, or edit the pool in the console. See
  [Update a pool](./cluster-pools#update-a-pool).

## Delete a cluster

You can delete a cluster from any live state, and the state decides whether
the delete is safe:

- **From `drained`, deletion is safe.** The system has already confirmed the
  cluster holds no work, so the cluster becomes `deleted` immediately and
  nothing is interrupted.
- **From `active` or `draining`, deletion is not safe.** The cluster becomes
  `deleting`: the system disconnects the cluster's workers and fails the
  actions on that cluster, but in a recoverable manner. If there are retries
  remaining for those actions, the system retries them on healthy clusters of
  the queue the work was submitted on. Keep in mind, however, that actions
  which came in through the co-named queue end up failed permanently, since
  moving a cluster to `deleting` also moves the co-named queue to `deleting`.
  Once nothing remains on it, the cluster moves to `deleted`. Apps assigned to
  the cluster are ignored: deletion neither evicts nor reassigns them, so stop or
  reassign them yourself. Only a [drain](#drain-and-reactivate-a-cluster) is
  strict about apps, by refusing to start while any is assigned. A `deleting`
  cluster is still listed and rejects every further
  lifecycle request: it cannot be drained, activated, deleted again, or
  undeleted.

> [!WARNING] Drain before you delete
> Deletion does not wait for running work and cannot be canceled. To take a
> cluster out of service without losing work,
> [drain it](#drain-and-reactivate-a-cluster) first, wait for `drained`, and
> only then delete it.

Deletion also does not remove Kubernetes pods that remain on the data plane,
app pods included. **You are responsible for cleaning up those pods.**

The cluster's [co-named queue](#the-co-named-queue) enters deletion with the
cluster. A drained queue becomes `deleted` immediately; an active or draining
queue becomes `deleting` until its cleanup finishes. This cluster-driven cascade
is the only way an `active` queue ever enters `deleting`; `flyte delete queue`
itself rejects an active queue. The cluster and queue reach `deleted`
independently and may finish in either order. Any other live queue
that explicitly names the cluster blocks deletion; remove the cluster from its
selector first. Wildcard (`*`) queues do not block deletion, and neither does a
soft-deleted queue that names the cluster: it keeps its reference, so it can
only be undeleted once the cluster is.

A queue whose selector you empty this way stops routing work anywhere until you
point it at another cluster **in its pool** (or
[move it to another pool](./queues#move-work-to-another-pool) once drained).

{{< tabs "delete-cluster" >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
flyte delete cluster prod-us-east-1
flyte delete cluster prod-us-east-1 --yes   # skip the confirmation prompt

# List deleted clusters, restore one
flyte get cluster --deleted
flyte undelete cluster prod-us-east-1
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
from flyteplugins.union.remote import Cluster

Cluster.delete("prod-us-east-1")
Cluster.undelete("prod-us-east-1")   # restore a deleted cluster
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

The command returns after the cluster becomes either `deleting` or `deleted`,
and says which. A `deleting` cluster remains visible in normal listings while
teardown runs; watch it with `flyte get cluster <name>`. Once `deleted`, it
disappears from normal listings and stops accepting status reports and
heartbeats. The record is retained and its name stays reserved, so registering
another cluster with the same name is rejected. `flyte get cluster <name>` still
returns the deleted cluster with its deletion time, and
`flyte get cluster --deleted` lists every deleted cluster.

A `deleting` cluster cannot be restored; wait for deletion to finish. Then use
`flyte undelete cluster <name>`. The cluster returns in the `drained` state, and
so does its co-named queue if that queue is `deleted`, even if it had been
deleted on its own before the cluster was. Undeleting the cluster is the only
way to bring that queue back: `flyte undelete queue` refuses it while the
cluster is deleted. A co-named queue that is still `deleting` is not touched;
it finishes deleting on its own, and you can undelete it separately afterwards.
The cluster's pool must itself be live; undelete the pool first if it was
deleted. Run `flyte update cluster <name> --activate` to reactivate cluster and
queue together.

## Monitor a cluster's GPUs

> [!NOTE] Preview
> The **GPUs** tab of a cluster's page in the console is a preview. It appears
> only when Union.ai has turned it on for your organization, and only if you
> have the `view_flyte_executions` action. Without either, the tab is hidden.
> If your organization doesn't have the tab, ask the Union.ai team whether it's
> available to you.
>
> The tab's GPU data is also part of the [Enterprise plan](../../deployment/product-tiers).
> On the Team plan, Union.ai refuses the data on clusters whose data plane it
> runs, unless it has made an exception for your organization. The tab then
> shows **You don't have access to this cluster's GPU nodes** instead. In that
> case the plan causes the message, not a missing permission, even though it
> asks for permission to view executions.

The **GPUs** tab shows each NVIDIA GPU in the cluster, what holds it, and how
busy it is, read live from the data plane. Totals at the top give the cluster's
GPUs, how many are allocated, and their average utilization.

Below the totals, a heatmap shows one cell per GPU, grouped by node pool. Each
pool heading lists its node count and free capacity. Within a pool, gaps
separate nodes; when a node has several whole GPUs, its cells are outlined as
one group. The legend gives each cell's state:

- **Free**: no pod holds the GPU.
- **Allocated**: a pod holds the GPU. The shade shows its utilization, from 0
  to 100%.
- **Stopping / held**: no pod holds the GPU, but it takes no new work, because
  its node is stopping or takes no new work, or the GPU is unhealthy.
- **Missing metrics**: a pod holds the GPU, but there is no utilization
  reading for it.
- **Allocation unknown**: the node is starting or not ready, or its pods
  couldn't be listed, so whether the GPU is in use is unknown.
- **GPU hardware fault**: a red border marks the GPU with the node's latest
  reported critical hardware fault.
- **Faulted GPU not identified**: a red exclamation mark beside a node whose
  latest reported critical hardware fault couldn't be matched to one of its GPUs.
- **Quarantined · no new work**: a dashed outline marks a whole node that is
  quarantined, so no new work is scheduled on it.

GPU fault detection and quarantine are off by default on {{< key product_name >}}
clusters, so by default the heatmap shows none of these last three states. To
turn them on for a Self-Managed data plane, see
[GPU fault handling](../../deployment/selfmanaged/configuration/gpu-fault-handling).

Nodes that don't report GPU capacity, such as a node scaling down, aren't
counted as GPUs. A pool with such nodes has a **Show *n* nodes not reporting
GPUs** toggle that adds them to the heatmap. A node with a critical GPU fault
or a quarantine stays in the heatmap without the toggle, even after it stops
reporting its GPUs, and you can still open it in the drawer. On a
Self-Managed data plane, this needs the `dataplane` chart at 2026.12.6 or later.

Hover over a cell for its details, or select it to open the node in a drawer.
From the drawer, open one GPU's metrics: utilization, memory, power,
temperature, and PCIe charts over a time range you choose. These metrics come
from the NVIDIA DCGM exporter, which the cluster's Prometheus scrapes. On a
Self-Managed data plane, the `dataplane` chart installs the exporter only when
`dcgm-exporter.enabled` is `true`, and its default is `false`. Pick an activity,
the time a pod held the GPU, from the charts or the searchable activity menu
to see its summary, with separate links to its action and its run where they
are known.

For a node with a GPU fault or a quarantine, the drawer sums up its current
state. Below the node's GPUs, the drawer lists its recent GPU faults, newest
first, including faults since released: when each happened, the affected GPU,
and the fault's code. Focus or hover over a fault's time for the
full timestamp, or over its code for what it means. A GPU's charts show its
faults alongside its activity: each fault is marked at its time, with a line
saying how it ended: the node is still quarantined or not quarantined yet, a
release lifted the quarantine at a given time, the GPU was back in use at a
given time, or the fault has since cleared. The chart shades each fault until
its release or the GPU's return to use, or to the chart's end while the fault is
current, and doesn't shade one that has since cleared. An activity during which
the GPU faulted says so in its summary.

The fault history and release times come from GPU quarantine, which keeps each
node's 10 most recent faults while it's on, including in dry run. In dry run,
quarantine records faults but no releases. Without GPU quarantine,
the drawer and charts show only the node's current fault. On a Self-Managed
data plane, the history needs the `dataplane` chart at 2026.12.6 or later; see
[GPU fault handling](../../deployment/selfmanaged/configuration/gpu-fault-handling).

A GPU split into MIG slices lists each slice in the drawer, with what holds it
and links to its action and run where they are known. The GPU's charts show
each slice's utilization and memory as its own line, and each slice links to its own
timeline, including slices since removed by a layout change. On a slice's
timeline, power, temperature, and PCIe charts are labeled as the whole GPU's,
shared by its slices. If the cluster's operator is too old to read a slice's
timeline, the drawer shows **This cluster's operator doesn't support MIG slice
timelines yet** instead. The whole GPU's timeline is still available.

On a GPU shared by time-slicing or MPS, an activity's summary says how many
other pods shared the GPU while it ran, since its numbers are theirs together.
On a node with several GPUs and no GPU fault watcher, only the DCGM exporter
names a shared GPU's holders, so the drawer notes that other pods may have
shared the GPU without being shown.

The page URL records the open node, GPU, slice, and activity, so a copied link
reopens the same drawer.

The tab's data, including each GPU's timeline, needs the
`view_flyte_executions` action across the whole organization. The built-in
Viewer, Contributor, and Admin policies grant it. A policy that grants it
only for a project or domain isn't enough, because a GPU's timeline shows
every project's work on that GPU.

On a run's page, **All activity on this GPU** in an attempt's metrics opens
that attempt's GPU in this drawer, including after the node is gone, for as
long as the cluster keeps that GPU's metrics. The link appears
only when the **GPUs** tab is turned on for your organization. Where the plan
refuses the tab's GPU data, the link still appears, but the drawer shows
**You can't view this GPU's timeline** instead of the GPU's activity. As on
the tab, the plan causes this message, not a missing permission, even though
it asks for permission to view the cluster's configuration.

## Troubleshoot a cluster

Two commands show, from a cluster's data plane, how its
{{< key product_name >}} components are configured and what they are logging.
Full options are in the [CLI reference](../../api-reference/flyte-cli).

- **`flyte get cluster-config <cluster>`** shows the current contents of the
  ConfigMaps the cluster's core components run from, such as `union-operator`,
  `leaseworker`, `flyte-propeller-config`, and
  `flyte-clusterresourcesync-config`. Use it when a configuration change doesn't
  seem to take effect: it shows what the ConfigMaps on the cluster hold, not
  what your values file says. A running component may not have loaded those
  contents yet, so a ConfigMap that is right doesn't prove the component is
  using it. Depending on the data plane's version, OAuth client secrets may
  show as `<redacted>` instead of their value; that is not a
  misconfiguration. `--config-map <name>` limits the
  output to one ConfigMap, and `--key <key>` to one key in it. `--raw` prints
  the values unformatted, for piping. `--key` and `--raw` both require
  `--config-map`. After the output, a **Not collected** line lists each ConfigMap
  the cluster could not return, with the reason: `not found` or
  `permission denied`.
- **`flyte get system-logs <cluster> -n <namespace>`** streams the logs of the
  cluster's system components. Use it when a component is misbehaving.
  `--namespace` (`-n`) is required: it is the Kubernetes namespace the
  components run in. `--application` picks the component: `unionoperator`
  (the default), `flytepropeller`, `leaseworker`, or `unionoperatorproxy`.
  `--since` or `--since-time` limits how far back the stream starts, and
  `--source` chooses between live pods and persisted logs; by default it reads
  live pods and falls back to persisted logs.

The console shows the same system logs live in the **Logs** tab of the
cluster's page, with a menu to pick the component.

### Who can run them

`flyte get cluster-config` needs the `view_cluster_config` action.
`flyte get system-logs` and the console's **Logs** tab need the
`support_system_logs` action. Of the
[built-in policies](../user-management#built-in-policies), only Admin holds
them; Contributor and Viewer don't. A custom role can grant either action.
Without `support_system_logs`, the **Logs** tab still appears, but says you
don't have access to system logs.

### Self-Managed: `permission denied` for every ConfigMap

In `dataplane` charts earlier than 2026.11.4, the operator proxy's own service
account can't read the component ConfigMaps. This affects a Self-Managed data
plane that runs the proxy under that account, which happens when
`commonServiceAccount.enabled` is `false` outside single-namespace mode (see
[Kubernetes RBAC](../../deployment/selfmanaged/kubernetes-rbac)).
`flyte get cluster-config` then succeeds but lists every ConfigMap as not
collected, with `permission denied`.
[Upgrade the data plane](../../deployment/selfmanaged/upgrade) to chart
2026.11.4 or later.

## Next

Once your clusters are registered and healthy, [create queues](./queues) to route
and govern the workloads that run on them.

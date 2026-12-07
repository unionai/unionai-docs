---
title: Clusters and queues
description: Group clusters into pools, register clusters, and create queues that route and rate-limit your workloads.
icon: cloud
weight: 11
variants: -flyte +union
mermaid: true
---

# Clusters and queues

> [!NOTE] Requires the `flyteplugins-union` plugin
> The `flyte` cluster, pool, queue, and node-groups commands and the Python objects on these
> pages are provided by the `flyteplugins-union` package. Install it with
> `pip install flyteplugins-union`. The node-groups commands need version 0.20.2 or later.

As a {{< key product_name >}} deployment grows past a single cluster, you need to
control *where* a workload runs and *under what limits*. Three primitives do this:

- **Cluster pool**: an isolation boundary. The clusters and queues inside a pool
  share one **data plane configuration**: the same object store, secret store,
  and container registry. Work cannot cross from one pool to another (see
  [Crossing a pool boundary](#crossing-a-pool-boundary)).
- **Cluster**: an execution cluster that lives in exactly one pool.
- **Queue**: what you submit work to. A queue lives in one pool, **routes** work to
  one or more clusters in that pool, and applies the concurrency, depth, and
  priority limits for the work it admits. A queue can also cap the CPU,
  memory, and GPUs its scheduled work uses, which is how teams share clusters without one
  team taking all of the capacity (see
  [Resource caps and scheduling](./resource-caps-and-scheduling)). Every cluster automatically gets a
  **co-named queue** that routes only to it, so any cluster can be targeted by
  name without creating anything (see
  [Queues you get for free](./queues#queues-you-get-for-free)).

## Tooling

Pools, clusters, and queues are managed with the `flyte` CLI or the
`flyteplugins.union.remote` Python objects, and are set up by your platform
administrator. These are administrative tasks; most workflow authors only need
[task-side queue routing](../tasks/task-configuration/queues).

## Standing up a Self-Managed cluster?

The pages here manage the **control-plane records** for pools, clusters, and
queues. They do not provision the **data plane** itself: the cloud resources
(object store, secret store, registry) and the install of the data plane on the
cluster (by the agent from the Union.ai UI, or by a Helm release you run).

If you run a Self-Managed deployment, provision the data plane first with
[Self-Managed deployment](../../deployment/selfmanaged/_index) (for example,
[Provision your AWS resources](../../deployment/selfmanaged/aws/_index)),
then use the commands here to add or change the pool, cluster, and queue records
that route work to it.

## How they fit together

```mermaid
flowchart TD
    Org["Organization"]
    Org --> PD
    Org --> PP

    subgraph PD["Cluster pool: default"]
        direction TB
        QD["Queue: default<br/>selector: *"]
        CA["Cluster A"]
        CB["Cluster B"]
        QD --> CA
        QD --> CB
    end

    subgraph PP["Cluster pool: prod"]
        direction TB
        QP["Queue: prod-queue<br/>selector: [Cluster C, Cluster D]"]
        QG["Queue: gpu-queue<br/>selector: [Cluster C]"]
        CC["Cluster C"]
        CD["Cluster D"]
        QP --> CC
        QP --> CD
        QG --> CC
    end
```

A **cluster pool** is an isolation boundary: both **clusters** and **queues** live
*inside* a pool, and everything in it shares one data plane. A **queue** routes
work to one or more clusters **in its own pool**, and the three queues above show
the routing choices you have:

- **`default`** uses the wildcard selector `*`: it spreads across every cluster in
  its pool that is healthy and `active`, and picks up new clusters automatically as
  they join. An unhealthy cluster stops receiving new work until it recovers — see
  [Wildcard routing](./queues#how-a-queue-routes).
- **`prod-queue`** names both clusters in its pool explicitly. The result looks
  like the wildcard today, but the membership is frozen: a *Cluster E* added to
  `prod` later gets no work from this queue until you add it to the selector.
- **`gpu-queue`** names a single cluster, pinning that lane to Cluster C while
  Cluster D stays free for other work.

The key invariant: a queue can never reach a cluster outside its pool, because a
run's inputs, code, and secrets are uploaded to that pool's data plane and no other
pool's clusters can read them. That is what makes a pool an isolation boundary.

### Crossing a pool boundary

Each pool has a separate data plane. A running workload cannot move between
pools because clusters in the destination pool cannot access the source pool's
data, images, code, or secrets.

A **queue** can move to another pool only after it is fully
[drained](./queues#drain-and-reactivate-a-queue). A **cluster** can move only
once its co-named queue is drained, which
[draining the cluster](./clusters#drain-and-reactivate-a-cluster) takes care
of. These requirements keep in-flight work from crossing the boundary. To route a
workload through another pool, make its dependencies available in the
destination data plane. Then move its drained queue or follow a
[drain-and-replace migration](./queues#move-work-to-another-pool).

> [!NOTE] The simple case is invisible
> Each cluster is assigned exactly one pool. A Union-Managed cluster, built with
> the **Add a cluster** wizard, gets a pool of its own: see
> [Multi-cluster and multi-cloud](../../deployment/byoc/multi-cluster). A
> Self-Managed cluster joins the pool you name, or the `default` pool if you name
> none. No organization starts with `default`: if Union.ai set up your organization, `default` is created when its first
> cluster is registered; if you created your organization yourself by
> [signing up](../../deployment/sign-up/_index), you
> [create `default`](../../deployment/selfmanaged/connect-a-cluster) before you
> register your first cluster. So if you run a single Self-Managed cluster, or several
> that share one bucket, secret store, and registry, you don't need to
> think about pools once `default` exists: your cluster lands in `default`,
> queues route to `default`, and you can skip straight
> to [Managing queues](./queues). Pools only matter once you have clusters with **distinct**
> data planes (for example, separate dev and prod cloud accounts).

## In this section

{{< grid >}}

{{< link-card target="cluster-pools" icon="box" title="Cluster pools" >}}
Group clusters that share a data plane. Create and manage pools, or stay on the `default` pool if you only have one.
{{< /link-card >}}

{{< link-card target="clusters" icon="cloud" title="Clusters" >}}
Register execution clusters into a pool, inspect their state, capacity, and bound queues, and read their component config and system logs.
{{< /link-card >}}

{{< link-card target="queues" icon="list-task" title="Managing queues" >}}
Create and manage the scheduling lanes that route workloads to a pool and enforce concurrency, resource caps, and priority.
{{< /link-card >}}

{{< link-card target="resource-caps-and-scheduling" icon="sliders" title="Resource caps and scheduling" >}}
Share clusters across teams with per-queue CPU, memory, and GPU caps, and choose how a queue schedules work when capacity is tight.
{{< /link-card >}}

{{< link-card target="node-groups" icon="server" title="Node groups" >}}
Inspect and update the node groups a cluster declares, the node shapes it can schedule onto.
{{< /link-card >}}

{{< link-card target="on-demand" icon="gpu-card" title="Union On-Demand" >}}
Run tasks on GPUs and CPUs that Union.ai provisions, operates, and bills by the minute, by sending runs to the union-ondemand queue.
{{< /link-card >}}

{{< /grid >}}

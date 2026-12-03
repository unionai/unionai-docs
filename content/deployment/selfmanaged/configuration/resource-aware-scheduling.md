---
title: Resource-aware scheduling
description: Give the scheduler your cluster's node pool configuration so it places work only where it fits, and report live node capacity to the console.
icon: cpu
weight: 2
variants: -flyte +union
---

# Resource-aware scheduling

With resource-aware scheduling, a queue places an action only on a cluster that can run it, waits when
a cluster is full, and fails up front an action that no cluster could ever run. The scheduler decides
this from your cluster's **node pool configuration**: the node pools, the size of a node in each pool,
the accelerators on it, and how far the pool can scale. For how queues, resource caps, and scheduling
policies work, see [Resource caps and scheduling](../../../user-guide/clusters-and-queues/resource-caps-and-scheduling)
in the user guide. This page covers what a self-managed data plane contributes and what you configure.

You declare the node pool configuration for each cluster with `flyte update node-groups`; the
scheduler reads only what is declared, not what the operator observes. Until a cluster has a
declaration, the scheduler treats it as able to run anything and places work on any healthy cluster
the queue routes to. Resource caps and the scheduling policy apply either way. This page covers the
declaration, the optional reporting of observed capacity, and, on a self-hosted control plane, the
scheduling strategy.

> [!NOTE] Data planes connected from the Union.ai UI
> The Helm values on this page are for a data plane installed with Helm. On a data plane connected from
> the Union.ai UI, the agent manages the chart values, so change them through Union.ai rather than with
> `helm upgrade`.

## What the scheduler uses

The scheduler reads two kinds of information about a cluster. Only the first one affects placement.

| Information | Source | Used for |
| --- | --- | --- |
| Node pool configuration | Declared by you with `flyte update node-groups` | Which clusters can run an action, how much room a cluster has at full scale, and which cluster is least loaded |
| Observed node capacity | Reported by the data plane operator when `nodeCapacity` is on; never used for placement | The **Node pools** tab on the cluster page: nodes, pods, CPU, memory, and accelerators in use per pool |

A queue's resource caps are a third limit, set on the queue itself. The scheduler applies them with or
without the node pool configuration.

## Version requirements

| What | Needs |
| --- | --- |
| `flyte get node-groups` and `flyte update node-groups`, and `NodeGroups` in Python | `flyteplugins-union` 0.20.2 or later, which runs with `flyte` 2.10.1 through 2.12.x |
| Queue resource caps from the CLI or Python | `flyteplugins-union` 0.16.0 or later (covered by the line above) |
| Writing node groups | Permission to manage the cluster (the `MANAGE_CLUSTER` action on it) |
| Observed node capacity on the **Node pools** tab | Data plane chart 2026.11.0 or later for the `nodeCapacity` switch. On a self-hosted control plane, also controlplane chart 2026.11.0 or later for the tab itself |
| Scheduling strategy on a self-hosted control plane | Controlplane chart `2026.9.7` or later |

On a Self-Managed deployment that connects to Union.ai's control plane, only the plugin, permission,
and data plane chart rows apply. The control plane rows apply only if you run the control plane
yourself (see [Self-hosted control planes](#self-hosted-control-planes)).

## Declare your node pools

The declaration is the list of node pools that task pods can land on, with what one node in each pool
offers and how far the pool can scale. The scheduler decides from it which clusters can run an action,
how much room a cluster has at full scale, and which cluster is least loaded.

Export the current declaration, edit it, and apply it back. `update` replaces the whole set, so always
work from the complete list:

```bash
flyte get node-groups <cluster> --export > node-groups.yaml
# edit node-groups.yaml
flyte update node-groups <cluster> -f node-groups.yaml
```

Without `-f`, `flyte update node-groups <cluster>` opens the declaration in `$EDITOR`. Either way the
command prints which groups are added, removed, or changed, and asks before removing one.

A declaration with two pools, an on-demand CPU pool and a spot/on-demand GPU pool. Each pool carries
the capacity of **one** of its nodes in `allocatable_resources`; the scheduler reads that — not the
instance-type name — to decide what fits:

```yaml
node_groups:
- name: cpu-workers
  min_nodes: 1
  max_nodes: 20
  node_disk_size_gbs: 100
  node_instance_types: [m6i.4xlarge]
  capacity_types: [CAPACITY_TYPE_ON_DEMAND]
  allocatable_resources:
  - name: CPU
    value: "15"
  - name: MEMORY
    value: "60Gi"
- name: gpu-h100
  min_nodes: 0
  max_nodes: 4
  node_disk_size_gbs: 500
  node_instance_types: [p5.48xlarge]
  capacity_types: [CAPACITY_TYPE_ON_DEMAND, CAPACITY_TYPE_SPOT]
  allocatable_resources:
  - name: CPU
    value: "189"
  - name: MEMORY
    value: "2000Gi"
  - name: GPU
    value: "8"
  accelerators:
  - device: H100
    manufacturer: NVIDIA
    count: 8
  labels:
    platform.union.ai/accelerator: nvidia-h100
```

Required per pool: `name`, at least one entry in `node_instance_types`, and `node_disk_size_gbs` (at
least 1). The instance-type name is free-form and is not resolved to a capacity, so a pool declares
what one of its nodes offers in `allocatable_resources` (positive `CPU` and `MEMORY` at least). A pool
with no `allocatable_resources` has no shape the scheduler can use and is skipped when deciding what
fits.

The export shows every field the scheduler reads, in the format the server stores: allocatable
resources per node, accelerators with their partition size, taints, and CPU architecture. Fill
`allocatable_resources` from the `Allocatable` section of `kubectl describe node` on a node of the pool
(it is below the node's physical capacity because the kubelet reserves some), and the rest from the
pool's definition in your cloud provider or autoscaler. Resource quantities are strings. Leave out
pools reserved for Union services or other workloads: a declared pool is a pool the scheduler counts
on.

> [!WARNING] Keep the declaration in sync with the cluster
> The scheduler decides from the declaration, not from the nodes that exist. Update it in the same
> change that adds, resizes, or removes a node pool. A GPU pool you added but did not declare is
> invisible to the scheduler: a task that asks for that GPU fails as `INFEASIBLE`, because no declared
> pool offers it. A pool you removed but left declared still counts as room, so work is placed on the
> cluster and then pends in Kubernetes. Turn on observed capacity (below) to see the declaration next to
> what the cluster is actually running on the cluster page's **Node pools** tab.

`NodeGroups.get` and `NodeGroups.set` in `flyteplugins.union.remote` do the same from Python; see the
[NodeGroups reference](../../../api-reference/union-plugin/flyteplugins.union.remote/nodegroups).

## Report observed node capacity

Turn on `nodeCapacity` to have the operator report each node pool's nodes, pods, CPU, memory, and
accelerators into cluster health. The cluster page's **Node pools** tab then shows your declaration
next to what the cluster is doing. The report is for you to read; the scheduler does not use it.

```yaml
config:
  operator:
    clusterHealth:
      nodeCapacity:
        enabled: true
        clusterWidePods: true
```

The setting renders a read-only `ClusterRole` that lets the operator list and watch nodes, and pods
when `clusterWidePods` is set. It is independent of `singleNamespace`: a single-namespace data plane
can report capacity without the broad operator `ClusterRole`.

Set `clusterWidePods: true` on a data plane with `singleNamespace: true`. Without it, a
single-namespace operator is limited to its own namespace, so it reports node counts and allocatable
capacity but not usage or accelerators.

A data plane that leaves `nodeCapacity` off reports no capacity rather than partial capacity, and the
heartbeat's namespace `ResourceQuota` totals are what the cluster page shows.

## Set resource caps on your queues

Caps are where you limit how much a queue may consume; node groups declare only what a node offers,
they do not cap usage. Caps need nothing from the data plane. Set them per queue with the CLI, Python,
or the console, as described in [Set caps on a queue](../../../user-guide/clusters-and-queues/resource-caps-and-scheduling#set-caps-on-a-queue).
Size each queue's `max_resources` and `max_accelerators` to the share of the cluster that queue may
hold, and choose `greedy_capacity` unless the queue runs gang-style jobs.

## Self-hosted control planes

If you run the control plane chart yourself, set the scheduling strategy in your control plane
values:

```yaml
services:
  leasor:
    configMap:
      leasor:
        runtime:
          scheduler:
            strategy: v2
```

With `v2`, queue resource caps and scheduling policies are enforced; `v3` behaves the same as `v2`.
Observed node capacity still shows on the **Node pools** tab when `nodeCapacity` is on.

The console's resource cap fields are hidden on a self-hosted control plane. Set caps with
`flyte create queue` and `flyte update queue`, or with `Queue.create` and `Queue.update` in Python.

## Verify

- `flyte get queue <name> --watch` shows each cap with its usage.
- The cluster page's **Node pools** tab lists your pools with live counts once `nodeCapacity` is on
  and the operator has pushed a snapshot.
- `flyte get node-groups <cluster>` shows the declaration the scheduler reads.
- A task that requests an accelerator no declared pool offers fails within seconds with error code
  `INFEASIBLE`, and the message names what each pool offers instead.

## See also

- [Resource caps and scheduling](../../../user-guide/clusters-and-queues/resource-caps-and-scheduling): caps, scheduling policies, and infeasible requests.
- [Clusters](../../../user-guide/clusters-and-queues/clusters): registering and inspecting clusters.
- [Interruptible task scheduling](./interruptible-scheduling): labeling spot and on-demand nodes.
- [Node pools](./node-pools): separating Union services from worker pods.
- [Data plane Helm chart reference](../helm-chart-reference/dataplane): `config.operator.clusterHealth.nodeCapacity`.

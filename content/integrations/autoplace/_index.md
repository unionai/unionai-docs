---
title: AutoPlace
description: Search several GKE clusters for GPU capacity at once with Dynamic Workload Scheduler flex-start, and run the task on the first cluster that gets it.
icon: gpu-card
weight: 3
variants: -flyte +union
---

# AutoPlace

The AutoPlace plugin runs a GPU task on whichever of several clusters gets the capacity first. Instead of pinning the task to one cluster's queue, you give its `AutoPlaceEnvironment` a list of queues, one per candidate cluster. Each time a parent task calls the task, the plugin asks every cluster for the machines at once, runs the task on the first cluster that reserves them, and releases the requests in the others.

The plugin ships one capacity provider, `GKEFlexStart`, which reserves machines through GKE's Dynamic Workload Scheduler (flex-start with queued provisioning). It supports NVIDIA GPUs only.

## Installation

Install the `flyteplugins-autoplace` package, version 2.16.0 or later, in the image of the `AutoPlaceEnvironment` and in the image of the parent task's environment, because the search runs in the parent task. It requires Python 3.11 or later.

## Prerequisites

In every candidate cluster:

- **A flex-start node pool with queued provisioning** for the accelerator the task requests, with a minimum of 0 nodes and the location policy `ANY`. Create the pool yourself before the first request arrives, rather than leaving it to node auto-provisioning.
- **A queue that routes to exactly that cluster, in the same cluster pool as the parent task.** The probe and the placed task are sent to the same queue, so they must land in the same cluster. A cluster in another pool can't read the parent's inputs and code bundle; see [Cluster pools](../../user-guide/clusters-and-queues/cluster-pools). Every registered cluster has a queue with the same name that routes only to it; see [The co-named queue](../../user-guide/clusters-and-queues/clusters#the-co-named-queue).
- **Permissions for the environment's service account** in each project namespace. The probes create, hand over and delete GKE `ProvisioningRequest` objects and their pod templates, which ordinary task service accounts can't. Grant the account a Kubernetes `Role` that allows `create`, `get`, `patch` and `delete` on `provisioningrequests` in the `autoscaling.x-k8s.io` API group, `create`, `patch` and `delete` on `podtemplates`, and `get` on `pods`. Without `patch`, a won request isn't handed over and is deleted along with its probe's pod.

The placed task and the probes run as the same service account, so it also needs everything the task itself needs, such as access to the run's object storage.

## Configure an environment

`AutoPlaceEnvironment` is a `TaskEnvironment` with these additional settings:

| Parameter | Description |
| --------- | ----------- |
| `cluster_queues` | Required. The queue names, one per candidate cluster. Must be non-empty and have no duplicates. |
| `service_account` | Required. The Kubernetes service account the task, the probes and the releases run as, in every candidate cluster. |
| `resources` | Required. The machines to reserve are derived from the environment's resources. |
| `provider` | The capacity provider: `"gke"` (the default) or a `GKEFlexStart` instance. |
| `search_deadline` | How long each probe waits for its cluster to reserve the capacity. Defaults to 1 hour. |

`GKEFlexStart` takes two optional settings:

- `max_run`: how long the provisioned nodes may live, and the cap on the placed task's deadline. Must be greater than zero and at most 7 days, the default.
- `accelerator`: the `cloud.google.com/gke-accelerator` value to request. Defaults to the value Flyte uses for the requested GPU.

An `AutoPlaceEnvironment` raises a `ValueError` when it's created with any of the following:

- `queue`: use `cluster_queues` instead.
- `plugin_config`: the environment sets it itself.
- A pod template given by name: pass a `flyte.PodTemplate` object instead.
- `reusable`.
- A GPU other than NVIDIA with the GKE provider.

The provider's probe tasks run in a separate environment, `gke-autoplace`, which is deployed with your environment.

## Example

The parent task's environment must list the `AutoPlaceEnvironment` in `depends_on`, so that it and the probe environment are deployed with it.

```python
from datetime import timedelta

import flyte
from flyteplugins.autoplace import AutoPlaceEnvironment
from flyteplugins.autoplace.gke import GKEFlexStart

image = flyte.Image.from_debian_base(python_version=(3, 12)).with_pip_packages("flyteplugins-autoplace")

gpu_env = AutoPlaceEnvironment(
    name="autoplace-train",
    image=image,
    resources=flyte.Resources(gpu="T4:1", cpu=2, memory="8Gi"),  # match a flex-start node pool you have
    cluster_queues=["<cluster-a>", "<cluster-b>"],  # one queue per candidate cluster
    service_account="autoplace",
    provider=GKEFlexStart(max_run=timedelta(hours=1)),
    search_deadline=timedelta(hours=1),
)


@gpu_env.task
async def train(x: int) -> str:
    import socket

    return f"{x} ran on {socket.gethostname()}"


driver_env = flyte.TaskEnvironment(
    name="autoplace-driver",
    image=image,
    resources=flyte.Resources(cpu=1, memory="1Gi"),
    depends_on=[gpu_env],
)


@driver_env.task
async def main() -> str:
    return await train(7)
```

Replace `<cluster-a>` and `<cluster-b>` with the queue names of your candidate clusters.

## How a call is placed

The search runs only when a task in the environment is called from a parent task, including a parent in a local run, where the probes have no cluster to reach and the call fails with `NoCapacityError`. Called directly, outside any task, the task runs as an ordinary function. Calling `task.override(queue=...)` pins the task to that queue and skips the search. A synchronous task in an `AutoPlaceEnvironment` must be called with `.aio()` from its parent task.

1. **Search.** The parent submits one probe to every queue in `cluster_queues`, each with `search_deadline` as its deadline. Each probe runs in its cluster and files a `ProvisioningRequest` for the task's pod shape. A probe returns once the capacity is provisioned, and fails if GKE gives up on the request or the deadline passes. A probe that fails doesn't end the search.
2. **Pick a winner.** The first probe to return wins and the other probes are cancelled. Every other queue's request is released by name, including clusters that provisioned capacity at the same moment as the winner.
3. **Place.** The task is submitted to the winner's queue with a pod template that claims the reserved nodes. The winner's request is released when the task finishes or fails.

If no probe reserves capacity, the call fails with `NoCapacityError`, which names each queue and why its probe failed.

The probes and the placed task are child actions with fixed names, so a retried parent replays the same search: it gets the same winner and re-attaches to the task it already submitted.

### Timeouts on the placed task

GKE holds provisioned nodes for 10 minutes waiting for a pod. The placed task's `max_queued_time` is capped at 8 minutes, the hold less two minutes, and its `deadline` at the provider's `max_run`. A tighter bound you set on the task is kept. If the task isn't scheduled within its queue time, the call fails with `NoCapacityError`. See [Retries and timeouts](../../user-guide/tasks/task-configuration/retries-and-timeouts) for these settings.

## Limitations

- **Losing clusters can boot idle nodes.** Deleting a `ProvisioningRequest` doesn't stop nodes GKE is already bringing up for it, so a cluster that loses a close race can start nodes that stay idle, and billed, until its autoscaler removes them.
- **A dead parent leaves the winner reserved.** The parent releases the winner after the task. If the parent dies and isn't retried, nothing releases it, and its nodes can stay up until `max_run`. Keep `max_run` close to what the task needs.
- **Single-pod tasks only.** Ray, multi-node (clustered) environments, reusable environments and TPUs are not supported.

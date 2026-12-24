---
title: GPU fault handling
description: Detect NVIDIA GPU faults on your data plane, keep new work off a faulted node, and get alerts.
icon: gpu-card
weight: 5
variants: -flyte +union
---

# GPU fault handling

The data plane can detect NVIDIA GPU faults and keep new work off a node whose GPU failed. Two features do this, and both are off by default:

| Feature | Chart value | What it does |
|---|---|---|
| **GPU fault watcher** | `unionNodeAgent.components.gpuFaultWatcher.enabled` | Runs in the Union node agent DaemonSet, on GPU nodes when it is the agent's only component. Reads GPU faults (Xid and SXid codes) from each GPU node's kernel log. Records a Warning event on the pods that held the GPU, so the fault shows on the run. For a fault that the GPU doesn't recover from, sets the node condition `GPUXidCritical`. It never takes a node out of scheduling. |
| **GPU quarantine** | `config.gpuQuarantine.enabled` | When `GPUXidCritical` becomes true, taints the node with `union.ai/gpu-quarantine:NoSchedule` and cordons it, so new work and retries go to other nodes. |

With the watcher on, a task that fails because of a GPU fault raises a typed error that names the fault. See [Handling GPU hardware faults](../../../user-guide/tasks/task-programming/error-handling#handling-gpu-hardware-faults-xid-errors).

## Requirements

- A `dataplane` chart at 2026.12.5 or later.
- The Union.ai image at 2026.11.3 or later for the watcher, and 2026.12.3 or later for quarantine. The chart doesn't render with an older release tag.
- `config.operator.disableClusterPermissions` off, for both features.
- For quarantine, [multi-namespace mode](../kubernetes-rbac#multi-namespace-mode) (`singleNamespace: false`). The default is single-namespace mode, and the chart doesn't render with quarantine on in that mode.
- For quarantine, [a service account for each component](../kubernetes-rbac#service-accounts) (`commonServiceAccount.enabled: false`). Quarantine can change any node, so the operator must not share its account, and no other workload may use the operator's account by name.
- Turn on the watcher and quarantine in one release per cluster only. If you turn on both, turn them on in the same release.

The watcher also runs in single-namespace mode. There it needs a cluster that serves ValidatingAdmissionPolicy (Kubernetes 1.30 or later), with `unionNodeAgent.restrictNodeWrites` left at its default, `true`. In that mode it records Warning events only on pods in the release namespace, and no events on nodes. The chart sets `GPU_FAULT_WATCHER_NODE_EVENTS=false`, so a Union.ai image that reads this variable logs a fault that no pod held, in place of a node event. An older image ignores it: the API server refuses each node event and the watcher logs the refusal. A critical fault still sets `GPUXidCritical`.

> [!WARNING] Change the mode before you turn on quarantine
> Multi-namespace mode needs a role binding in each work namespace, and separate service accounts each need a cloud identity. Without them, tasks fail with `Forbidden` or lose access to storage. Follow [Kubernetes access controls](../kubernetes-rbac) first, and check that tasks run.

## Turn on fault handling

1. Add these values:

   ```yaml
   singleNamespace: false
   commonServiceAccount:
     enabled: false
   unionNodeAgent:
     enabled: true
     components:
       gpuFaultWatcher:
         enabled: true
   config:
     gpuQuarantine:
       enabled: true
       dryRun: true
   ```

   `dryRun: true` is the default. In dry run, quarantine reports what it would do and changes no nodes.

2. [Upgrade the data plane](../upgrade), and check that each GPU node has a ready node agent pod:

   ```bash
   kubectl get pods -n <namespace> -o wide -l app.kubernetes.io/name=union-node-agent
   ```

3. After a fault, read what quarantine would have done:

   ```bash
   kubectl get events -A --field-selector reason=GPUQuarantineDryRun
   ```

4. Set `config.gpuQuarantine.maxQuarantinedNodes` above 0 and below your number of GPU nodes. The default is 5. This limit keeps a problem that affects every node, such as a bad driver update, from taking all your GPU nodes out of scheduling.

5. Set `dryRun: false` and upgrade again. Nodes that already have a true `GPUXidCritical` condition are quarantined right away.

To use detection without quarantine, set only `unionNodeAgent.enabled: true` and `unionNodeAgent.components.gpuFaultWatcher.enabled: true`. New work can then still land on a faulted node.

## What happens to a quarantined node

- **Running work continues.** Quarantine doesn't evict pods, drain the node, or delete it.
- **No new work lands on the node.** This includes its healthy GPUs.
- **The node stays quarantined** until you release or replace it. If Karpenter manages the node and consolidation is on, Karpenter can remove it once it's empty, as it does any empty node.

After some faults, such as Xid 79 (the GPU has fallen off the bus), a task can hang instead of failing, which keeps the node from emptying. Set `max_runtime` in the task's `flyte.Timeout` so that a hung attempt ends.

## Release or replace a node

Check that the node has the quarantine taint:

```bash
kubectl get node <node> -o jsonpath='{.spec.taints[?(@.key=="union.ai/gpu-quarantine")]}'
```

- **The taint is there and the GPU is fixed.** Release the node:

  ```bash
  kubectl annotate node <node> union.ai/gpu-quarantine-release="<your name or ticket>"
  ```

  The operator clears the condition, removes the taint, and, if quarantine cordoned the node, lets new work land on it again. If the GPU faults again, the node is quarantined again.

- **The taint is there and the GPU isn't fixed.** Drain the node and replace it, for example with `kubectl delete node <node>` under Karpenter, or by terminating the instance in its node group.

- **There's no taint.** Quarantine is off, in dry run, or at its limit. The release annotation does nothing, so replace the node.

Release a node only with the annotation. If you clear `GPUXidCritical` another way, the node stays quarantined.

## Alerts

Set `monitoring.alerting.enabled: true` to add these alerts for the features that are on. They read the watcher's metrics through the PodMonitor `union-gpufaultwatcher`, which the chart adds with `monitoring.serviceMonitors.enabled` (on by default). The alerts are in a `PrometheusRule`, so they need the Prometheus Operator, such as the one in the [cluster health monitoring stack](./monitoring#cluster-health-monitoring). All of them have severity `warning`.

| Alert | Fires when | What to do |
|---|---|---|
| `UnionDPGPUFaultDetected` | A critical fault was recorded on a node in the last 10 minutes, or the watcher reported one late after a restart or a scrape gap. | Check that the node's `GPUXidCritical` condition is true. Then check the GPU, and release or replace the node. |
| `UnionDPGPUFaultUnresolved` | `GPUXidCritical` has been true on a node for 1 hour. | Release or replace the node. If it has no quarantine taint, new work can still land on it. |
| `UnionDPGPUQuarantineHeld` | For 1 hour, a node has been quarantined although its condition was cleared without the release annotation. | Check the GPU, then release or replace the node. |
| `UnionDPGPUFaultWatcherUnavailable` | For 30 minutes, a node at least 10 minutes old has had no ready node agent pod, an agent pod has waited more than 10 minutes without a node, the agent DaemonSet has lacked a pod, or no agent DaemonSet is reported. With the watcher as the agent's only component, the agent runs on GPU nodes only. | Find the pod with the command in [Turn on fault handling](#turn-on-fault-handling). Look for an eviction, a node at its pod limit, or a crash loop. Next to another component, the agent requests `unionNodeAgent.resources`, so look first for a crash loop or a component that is not ready. |

The chart also adds a Grafana dashboard, **Union Dataplane: GPU Fault Handling** followed by the release namespace and name, with quarantined and held nodes, critical faults by node and GPU, and watcher availability.

## Signals for your own automation

| Signal | Where | Meaning |
|---|---|---|
| `GPUXidCritical` condition | Node status | True after a critical fault. The reason is the fault, such as `Xid79`. Only a release or a replacement clears it. |
| `union.ai/gpu-quarantine` taint | Node | The node is quarantined. The value is the fault. |
| `union.ai/gpu-fault-history` annotation | Node | The node's last 10 faults as JSON, newest first. Written when `config.gpuQuarantine` is enabled with `config.gpuQuarantine.faultHistory.enabled` (default `true`), including in dry run. It's lost when the node is deleted. |
| `[gpu-health]` Warning events | Pods that held the GPU | The GPU and the fault code. |
| `GPUQuarantine*` events | Nodes | What quarantine did or would do, such as `GPUQuarantined`, `GPUQuarantineDryRun`, `GPUQuarantineCapReached`, and `GPUQuarantineReleased`. |

### Metrics

| Metric | Type | Meaning |
|---|---|---|
| `union_gpufaultwatcher_last_fault_timestamp_seconds` | Gauge | Unix time of the latest fault, by `node`, `gpu`, `UUID`, `kind`, `code`, `severity`, and `source`. |
| `union_gpufaultwatcher_faults_total` | Counter | Faults recorded, with the same labels. A fault counts once, however many pods shared the GPU. |
| `union_gpuquarantine_quarantined_nodes` | Gauge | Nodes that are quarantined. |
| `union_gpuquarantine_held_nodes` | Gauge | Quarantined nodes whose condition was cleared without the release annotation. |
| `union_gpuquarantine_node_quarantined` | Gauge | Quarantined nodes, by `node` and `reason`. |
| `union_gpuquarantine_actions_total` | Counter | What quarantine did, by `action` and `result`. In dry run, `result` is `dry_run`. |

- **To alert on new faults, use the timestamp.** The counter's first sample already includes a fault, which `increase()` misses. The watcher keeps the timestamp in memory, so use `max_over_time` with a window longer than your alert's window.
- **Aggregate the quarantine gauges with `max`.** One operator replica reports them, and the others report the node counts as 0.

## Turn off quarantine

If you turn off quarantine while nodes are quarantined, their taints and cordons stay, and the release annotation stops working. Release or replace every quarantined node first. Then check that no node has the taint:

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints[*].key'
```

If no row shows `union.ai/gpu-quarantine`, set `config.gpuQuarantine.enabled: false` and upgrade the data plane.

## Related pages

- [Monitoring](./monitoring)
- [Kubernetes access controls](../kubernetes-rbac)
- [Monitor a cluster's GPUs](../../../user-guide/clusters-and-queues/clusters#monitor-a-clusters-gpus)

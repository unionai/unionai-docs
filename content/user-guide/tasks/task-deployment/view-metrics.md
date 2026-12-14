---
title: View metrics
description: Read the CPU, memory, and GPU charts for an action attempt, and use them to find idle, throttled, or failing GPUs.
icon: graph-up
weight: 3
variants: -flyte +union
---

# View metrics

The **Metrics** tab of an action shows what each attempt used while it ran. Use it to size a task's resources, and to see whether a GPU was busy, idle, or throttled.

Open a run in the console, select an action, and open the **Metrics** tab. If the action ran more than once, choose the attempt you want.

Every task action has two charts:

| Chart | Shows |
|---|---|
| **CPU Cores Quota** | CPU cores used, against the cores allocated |
| **Memory Quota** | Memory used, against the memory allocated |

An action that requests a GPU has the GPU charts below as well. **CPU Cores Quota** is then the first chart under **Compute**, and **Memory Quota** is the first under **Memory**.

## GPU charts

Each chart has a line per GPU. If the action runs several pods, each pod has its own color, and its GPUs are shades of that color. Select a pod in a chart or its legend to show only that pod in every chart.

If the cluster reports GPU faults, a vertical line on every GPU chart marks the time of each [Xid error](../task-programming/error-handling#handling-gpu-hardware-faults-xid-errors) in the attempt.

On a [shared GPU](../task-configuration/resources#shared-gpus-time-slicing), the values are for the whole GPU, not one task's share. By default, the cluster records the GPU's metrics for only one of the pods that share it. The other tasks' GPU charts can then be empty.

### Compute

| Chart | Shows |
|---|---|
| **GPU Utilization** | Share of time that any work ran on the GPU |
| **SM Active Cycles** | Share of cycles in which a streaming multiprocessor (SM), the GPU's compute unit, had work |
| **SM Occupancy** | How full the SMs were, as a share of the most work they can hold |
| **Tensor Core Activity** | Share of time the tensor cores were active |
| **DRAM Active** | Share of time the GPU's memory was sending or receiving data |

### Memory

| Chart | Shows |
|---|---|
| **GPU Memory Allocated** | Share of the GPU's memory in use |

### GPU health

| Chart | Shows |
|---|---|
| **Temperature** | GPU temperature, and memory temperature where the GPU reports it |
| **Power Draw** | Power in watts |
| **Clocks** | SM clock and memory clock speeds in MHz |
| **Throttling** | Share of time the GPU slowed down because of its power limit or its temperature |
| **Memory Errors** | Double-bit ECC errors, and rows of memory remapped after uncorrectable errors. Remapped rows are a running total for the GPU, so the line can start above zero |

### Interconnect

| Chart | Shows |
|---|---|
| **PCIe Throughput** | Data sent (TX) and received (RX) over PCIe |

## Read the GPU charts

| What you see | Likely cause | What to try |
|---|---|---|
| **GPU Utilization** is low or drops to zero between steps | The GPU waits for data | Load data in parallel, or prefetch it |
| **GPU Utilization** is high but **SM Active Cycles** is low | Small operations keep the GPU busy without filling it | Use a larger batch size |
| **Tensor Core Activity** is near zero during training | The model runs in full precision | Use mixed precision |
| **GPU Memory Allocated** stays low | The GPU is larger than the task needs | Request a smaller GPU, or a [shared GPU or MIG partition](../task-configuration/resources#nvidia-gpus) |
| **Throttling** is above zero for long periods | The GPU is at its power limit or too hot | Compare **Power Draw** and **Temperature** over the same time. If the temperature is high, tell whoever runs the cluster |
| **Memory Errors** goes up during the attempt | The GPU's memory is failing | Tell whoever runs the cluster, and [run the task on another GPU](../task-programming/error-handling#handling-gpu-hardware-faults-xid-errors) |

## When a chart is empty

| Message | Meaning |
|---|---|
| **No data (action under 30 seconds)** | The attempt was too short to measure. |
| **Waiting for the attempt to start** | The pod isn't running yet. |
| **Not reported by this GPU / cluster** | The GPU doesn't report that value, or the cluster doesn't collect it. |
| **Deleted in accordance with your organization's data retention policy** | The attempt is older than your organization keeps metrics. |

If every GPU chart says **Not reported by this GPU / cluster**, check that the cluster runs the NVIDIA DCGM exporter, which collects GPU metrics. On a Self-Managed data plane it is off by default. See [Monitoring](../../../deployment/selfmanaged/configuration/monitoring).

With the exporter on, Self-Managed and Union-Managed (self-serve) data planes still store only some of the GPU metrics by default. **Clocks**, **Throttling**, **Memory Errors**, and **PCIe Throughput** say **Not reported by this GPU / cluster**, and **Temperature** has no memory temperature.

## Related pages

- [View logs](./view-logs)
- [Monitor a cluster's GPUs](../../clusters-and-queues/clusters#monitor-a-clusters-gpus)
- [Resources](../task-configuration/resources)

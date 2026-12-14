---
title: Resources
description: Set the CPU, memory, GPU, and storage a task's container gets.
icon: cpu
weight: 2
variants: +flyte +union
---

# Resources

Task resources specify the computational limits and requests (CPU, memory, GPU, storage) that will be allocated to each task's container during execution.

To specify resource requirements for your task, instantiate a `Resources` object with the desired parameters and assign it to either
the `resources` parameter of the `TaskEnvironment` or the `resources` parameter of the `override` function (for invocation overrides).

Every task defined using that `TaskEnvironment` will run with the specified resources.
The task decorator takes no `resources` argument. To give one task different resources, define it in its own `TaskEnvironment` or call `override(resources=...)` when you invoke it. If the environment sets `reusable`, also pass `reusable="off"` in the same `override` call.

If neither the `TaskEnvironment` nor an `override` specifies `resources`, the default resource allocation will be used.

## Resources data class

For the full class definition, parameter types, and accepted formats, see the [`Resources` API reference](../../../api-reference/flyte-sdk/flyte/resources).

The main parameters are:

- **`cpu`**: CPU allocation, as a number, string (`"500m"`), or `(request, limit)` tuple.
- **`memory`**: Memory with Kubernetes units, such as `"4Gi"`, or a `(request, limit)` tuple. Leave headroom below a node's total RAM: its *allocatable* memory is smaller (the kubelet reserves overhead for the OS and system daemons), so a request near a node's nominal capacity can leave the pod stuck `Pending`.
- **`gpu`**: GPU or other accelerator allocation, as `"A100:2"`, an integer count, or `flyte.GPU()`, `flyte.TPU()`, `flyte.AMD_GPU()`, or `flyte.Device()` for advanced config. See [Accelerators](#accelerators) below.
- **`disk`**: Ephemeral storage, such as `"10Gi"`.
- **`shm`**: Shared memory, such as `"1Gi"` or `"auto"`.

{{< variant union >}}
{{< markdown >}}
For how task resource requests interact with project-domain quotas as you scale across teams, see [Resource management and multi-team scaling](../../project-patterns/resource-management).
{{< /markdown >}}
{{< /variant >}}

## Ephemeral storage

The `disk` parameter requests *ephemeral storage* — node-local scratch disk for the task's container. Set it as a string with Kubernetes units, for example `"50Gi"`:

```python
env = flyte.TaskEnvironment(
    name="etl_env",
    resources=flyte.Resources(cpu=2, memory="4Gi", disk="50Gi"),
)
```

Under the hood, `disk` maps to the Kubernetes [`ephemeral-storage`](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#local-ephemeral-storage) resource on the task's container.

**What it covers.** Ephemeral storage is the local disk a task writes to while it runs: the container's writable filesystem and any temporary files your code creates on the local filesystem during execution (downloaded datasets, intermediate outputs, model checkpoints staged before offload). It is distinct from the offloaded storage backing `flyte.io.File` and `flyte.io.Dir`, which lives in the blob store rather than on the node.

**Lifecycle.** Ephemeral storage is tied to the task's pod: it is provisioned when the task starts and reclaimed when the pod terminates. Nothing written to it survives beyond the task run, so use it for scratch work — persist anything you need to keep to a `flyte.io.File` or `flyte.io.Dir` in object storage.

**Single value, not a request/limit range.** Unlike `cpu` and `memory`, `disk` takes a single string, not a `(request, limit)` tuple.

**Default behavior.** Flyte does not set an `ephemeral-storage` request or limit when `disk` is unset. (A cluster-level Kubernetes `LimitRange`, if configured, may still inject a default.) The pod can still write to node-local disk, but it may be evicted if the node comes under storage pressure. Tasks doing heavy local data processing should set `disk` explicitly.

{{< variant union >}}
{{< markdown >}}
For how ephemeral-storage sizing plays out as you scale across teams and quotas, see [Be explicit about ephemeral storage](../../project-patterns/resource-management#be-explicit-about-ephemeral-storage).
{{< /markdown >}}
{{< /variant >}}

## Examples

### Usage in `TaskEnvironment`

Here's a complete example of defining a `TaskEnvironment` with resource specifications for a machine learning training workload:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/resources/resources.py" fragment="task-env" lang="python" >}}

### Usage in a task-specific override

{{< code file="/unionai-examples/v2/user-guide/task-configuration/resources/resources.py" fragment="override" lang="python" >}}

For complete format specifications for each resource type (CPU, memory, GPU/TPU/Device, disk, shared memory), including accepted string formats, request/limit ranges, GPU partitioning, and supported accelerator types, see the [`Resources` API reference](../../../api-reference/flyte-sdk/flyte/resources).

## Accelerators

To run a task on a hardware accelerator — an NVIDIA or AMD GPU, a Google TPU, an AWS Trainium/Inferentia (Neuron) chip, an Intel Habana Gaudi device, or, on a devbox only, a Mac's Apple Silicon GPU — set the `gpu` parameter of `Resources`. Despite its name, `gpu` selects any supported accelerator type.

You can request an accelerator in three ways:

- **Type-and-count string** — `"<device>:<count>"`, for example `"T4:1"` or `"A100:8"`. This is the most common form.
- **Integer count** — `gpu=2` requests that many GPUs of whatever type is available.
- **Device object** — `flyte.GPU()`, `flyte.TPU()`, `flyte.AMD_GPU()`, `flyte.APPLE_SILICON()`, or `flyte.Device()` for advanced configuration such as GPU partitioning (MIG) and TPU slice topologies.

The `gpu` value can be set on the `TaskEnvironment` (applying to every task in it) or on a per-task `override`, exactly like the other resource fields shown above. If the environment sets `reusable`, the `override` must also pass `reusable="off"`.

> [!NOTE]
> Which accelerator types are actually available depends on your deployment and the node pools configured in your cluster. Requesting a type that no node provides will leave the task's pod `Pending`. For Apple Silicon, see [Apple Silicon (devbox only)](#apple-silicon-devbox-only).

For the full list of accepted accelerator strings and device-configuration options, see the [`Resources` API reference](../../../api-reference/flyte-sdk/flyte/resources).

### NVIDIA GPUs

Request an NVIDIA GPU by type and count:

```python
import flyte

env = flyte.TaskEnvironment(
    name="nvidia",
    resources=flyte.Resources(gpu="T4:1"),  # one NVIDIA T4
)
```

Supported NVIDIA types include `T4`, `L4`, `L40s`, `A10`, `A10G`, `A100`, `A100_80G`, `B200`, `H100`, `H200`, `V100`, `RTX_PRO_4500`, and `RTX_PRO_6000`.

The names `A100_80G`, `RTX_PRO_4500`, and `RTX_PRO_6000` require `flyte` 2.11.3 or later. Earlier releases spell `A100_80G` and `RTX_PRO_6000` as `A100 80G` and `RTX PRO 6000`, and have no RTX PRO 4500 type.
From `flyte` 2.11.4, the earlier spellings `A100 80G` and `RTX PRO 6000` still work as deprecated aliases and log a deprecation warning. `flyte` 2.11.3 rejects them.
In the string form, `RTX_PRO_4500` is accepted only with a count of 1 (`"RTX_PRO_4500:1"`).

#### GPU partitioning (MIG)

To request a Multi-Instance GPU (MIG) partition, use `flyte.GPU()` with a `partition`:

```python
resources=flyte.Resources(gpu=flyte.GPU(device="A100", quantity=1, partition="1g.5gb"))
```

Partitioning is available on `A100`, `A100_80G` (`A100 80G` before `flyte` 2.11.3), `H100`, `H200`, and, from `flyte` 2.12.0, `RTX_PRO_6000`.

#### Shared GPUs (time-slicing)

A shared GPU runs several tasks at once on one physical GPU. Use one for work that doesn't keep a whole GPU busy, such as development, small models, or light inference. Add `shared` to the device name:

```python
resources=flyte.Resources(gpu="T4 shared:1")
```

The same request as a device object is `flyte.GPU("T4 shared", 1)`.

The shared devices are `T4 shared`, `L4 shared`, `A10 shared`, `A10G shared`, and `L40S shared`. They require `flyte` 2.12.0 or later. On open-source Flyte, they also require flyteorg/flyte `v2.0.53` or later.

- **Include the count in the string form.** `"T4 shared:1"` is valid. `"T4 shared"` raises a `ValueError`, and so does `"T4 shared:2"`, because the string form takes only a count of 1.
- **Your cluster needs a node pool for shared GPUs of that model.** Without one, the task's pod stays `Pending`, because a shared request doesn't fall back to a whole GPU. The pool's nodes need an NVIDIA device plugin configured for time-slicing, and an accelerator label with the shared value, such as `nvidia-tesla-t4-shared` for `T4 shared`. If you don't run the cluster yourself, ask whoever does to add the pool.
- **Tasks on the same GPU share its memory.** Time-slicing doesn't limit how much memory each task uses, so one task can cause an out-of-memory error in another. To give each task its own GPU memory, use a [MIG partition](#gpu-partitioning-mig).
- **A shared device takes no `partition`.**

### Google TPUs

Use `flyte.TPU()` with the device type and, optionally, a slice topology:

```python
resources=flyte.Resources(gpu=flyte.TPU(device="V5P", partition="2x2x1"))
```

Supported TPU device types are `V5E`, `V5P`, and `V6E`. `V5E` requires `flyte` 2.8.0 or later.

### AMD GPUs

Request an AMD GPU by type and count, or with `flyte.AMD_GPU()`:

```python
resources=flyte.Resources(gpu="MI300X:1")
```

Supported AMD types include `MI100`, `MI210`, `MI250`, `MI250X`, `MI300A`, `MI300X`, `MI325X`, `MI350X`, and `MI355X`.

The string form and `flyte.AMD_GPU()` accept a count of 1 or 8, for example `"MI355X:8"` or `flyte.AMD_GPU("MI355X", 8)`. A count of 8 requires `flyte` 2.13.2 or later. For any other count, use `flyte.Device(quantity=..., device_class="AMD_GPU", device=...)`.

### AWS Trainium and Inferentia (Neuron)

Request AWS Neuron accelerators — Trainium (`Trn`) or Inferentia (`Inf`) — by type and count:

```python
resources=flyte.Resources(gpu="Trn1:1")
```

Supported types include `Trn1`, `Trn1n`, `Trn2`, `Trn2u`, `Inf1`, and `Inf2`.

### Intel Habana Gaudi

Request an Intel Habana Gaudi accelerator by type and count:

```python
resources=flyte.Resources(gpu="Gaudi1:1")
```

### Apple Silicon (devbox only)

On a devbox started with `flyte start devbox --apple-silicon`, request the Mac's GPU with `gpu="AppleSilicon"` or `gpu=flyte.APPLE_SILICON()`. `"AppleSilicon:1"` is also accepted; a higher count is rejected:

```python
resources=flyte.Resources(gpu="AppleSilicon")
```

Requires `flyte` 2.12.0 or later. On a remote cluster whose backend includes Apple Silicon support, the task fails with `APPLE_SILICON_NOT_AVAILABLE`. On a backend that predates it, the task's pod stays `Pending` instead. For setup and requirements, see [Using the Apple Silicon GPU](../../get-started/run-modes/running-devbox#using-the-apple-silicon-gpu).

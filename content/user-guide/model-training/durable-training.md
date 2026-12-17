---
title: Durable training
description: Keep long training jobs from losing progress to preemption, node failures, out-of-memory errors, and scarce GPU capacity.
icon: shield-check
weight: 6
variants: +flyte +union
---

# Durable training

The longer a training job runs, the more likely something under it fails: a spot node is reclaimed, a node fails, a batch runs out of memory, or the cluster has no free H100s. Flyte turns each of these into something your code handles, instead of a run you start over.

| Failure | What to use | What happens |
|---|---|---|
| The task's pod is preempted or its node shuts down | `flyte.Checkpoint` | The platform reschedules the task even without `retries`, and the next attempt loads the last checkpoint. The relaunch doesn't use one of the task's `retries` |
| The task's code fails | `retries` with `flyte.Checkpoint` | The next attempt loads the last checkpoint and continues from there |
| A node in a multi-node job fails, or the job is preempted after it starts | `ClusterFailurePolicy` | The whole group restarts in place and resumes from the checkpoint |
| The container runs out of memory | `flyte.errors.OOMError` with `override` | The driver retries the task with more memory |
| The GPU type you asked for isn't available | `max_queued_time` with `override` (Union backend only) | The driver moves on to the next GPU type |
| A later stage fails | Recovery or caching | A new run reuses the stages that already succeeded |

## Resume from a checkpoint after a retry

`flyte.ctx().checkpoint` is a per-task store in your object store. It survives across a task's retries. Save to it as training progresses, and load from it at the start of the task:

{{< code file="/unionai-examples/v2/user-guide/task-programming/intra-task-checkpoints/pytorch_checkpoint.py" fragment="task" lang=python >}}

Save the optimizer state and the step or epoch along with the weights, so the resumed attempt continues the same schedule. To connect a framework's own checkpointing, such as the Hugging Face `Trainer` or Lightning's `ModelCheckpoint`, use a callback. See [Intra-task checkpoints](../tasks/task-programming/intra-task-checkpoints), and the [Brain tumor MRI classification](../../tutorials/biotech-healthcare/tumor-detection/_index) tutorial for a Lightning training task that resumes this way.

## Use spot capacity

Spot and preemptible GPUs cost a fraction of on-demand ones. With checkpoints in place, a preemption costs only the work since the last save. Set `interruptible=True`. A preemption is a system failure, so the platform reschedules a preempted task even when it sets no `retries`.

{{< variant union >}}
{{< markdown >}}
Each relaunch is a new attempt that uses one of the platform's system retries, not one of the task's `retries`. The platform allows 4 system retries by default, and a task can lower that limit with `on_system_error` (see [Limit system retries](../tasks/task-configuration/retries-and-timeouts#limit-system-retries)). When the task has neither a system retry nor a user retry left, its final attempt runs on on-demand compute. Set `retries` for failures in your own code:
{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}
The open-source Flyte backend relaunches a preempted task within the same attempt, so preemptions don't use the task's `retries`. By default it allows three system failures per attempt, and a fourth fails the task. Set `retries` for failures in your own code:
{{< /markdown >}}
{{< /variant >}}

```python
import flyte

train_env = flyte.TaskEnvironment(
    name="train",
    resources=flyte.Resources(gpu="A100:8"),
    interruptible=True,
)


@train_env.task(retries=2)  # for failures in the training code; preemptions don't use these
async def train(epochs: int) -> flyte.io.Dir: ...
```

Keep the driver and evaluation tasks on on-demand capacity with `interruptible=False`. See [Interruptible tasks](../tasks/task-configuration/interruptible-tasks-and-queues).

## Restart a multi-node job

When one pod of a clustered job fails, the other ranks can't continue. `ClusterFailurePolicy` restarts the whole group in place:

```python
import flyte
from flyte.clustered import ClusterFailurePolicy, ClusteredTaskEnvironment, TorchRun

env = ClusteredTaskEnvironment(
    name="pretrain",
    resources=flyte.Resources(gpu="H100:8", shm="16Gi"),
    replicas=4,
    nproc_per_node=8,
    runtime=TorchRun(),
    failure_policy=ClusterFailurePolicy(max_restarts=2, restart_on_host_maintenance=True),
)
```

- `max_restarts` is the number of in-place restarts before the attempt fails. They don't count against the task's `retries`.
- `restart_on_host_maintenance=True` makes a restart caused by a node eviction free, so planned maintenance doesn't use up `max_restarts`.
- `resume_after_preemption=True` keeps the attempt when Kueue preempts the job after it started. The job waits to be readmitted and then resumes, without using a retry. It needs `flyte` 2.12.5 or later and, on the open-source Flyte backend, v2.0.54 or later. Without it, a preemption ends the attempt, so set `retries` on the task.

Pod-local disk is wiped on a restart, so write checkpoints from rank 0 to `flyte.ctx().checkpoint`. `flyte.ctx().restart_attempt` counts the in-place restarts, which is useful for logging. See [Clustered task environment](../tasks/task-configuration/clustered-task-environment#checkpointing).

## Recover from out-of-memory errors

When a container runs out of host memory, the parent task receives `flyte.errors.OOMError` and can call the task again with more memory:

```python
import flyte.errors


@driver_env.task
async def main(epochs: int) -> flyte.io.Dir:
    for memory in ["256Gi", "512Gi", "1Ti"]:
        try:
            resources = flyte.Resources(gpu="A100:8", memory=memory)
            return await train.override(resources=resources, retries=flyte.RetryStrategy(count=0))(epochs=epochs)
        except flyte.errors.OOMError:
            continue
    raise RuntimeError("Out of memory at every size")
```

`override` keeps the task's own `retries` unless you pass a nonzero count or a `flyte.RetryStrategy`: it ignores `retries=0`. `retries=flyte.RetryStrategy(count=0)` sends an out-of-memory error straight back to the driver, instead of trying the same size again first.

Running out of GPU memory is different: the framework raises its own exception, such as `torch.cuda.OutOfMemoryError`. See [Error handling](../tasks/task-programming/error-handling#out-of-memory-on-the-gpu) to catch it and retry with a smaller batch.

{{< variant flyte >}}
{{< markdown >}}

## Handle GPU hardware faults

These errors need the open-source Flyte backend v2.0.45 or later. Each GPU node also needs a health daemon that records Xid faults as Kubernetes Warning Events, with reason `GPUXidError` or `GPUSXidError`, on the task's pod. Flyte doesn't ship this daemon, and without one the platform doesn't raise these errors.

When the platform attributes a failure to a GPU fault, such as a GPU that fell off the bus or an uncorrectable ECC error, the driver receives `flyte.errors.GPUFaultSystemError`. By then the platform has already retried the task as a system failure, and those retries can land on the same faulty node. Move the task to a different GPU type or queue instead of retrying in place. `flyte.errors.GPUFaultUserError` means your code caused the fault, so fix the code rather than retrying. See [Handling GPU hardware faults](../tasks/task-programming/error-handling#handling-gpu-hardware-faults-xid-errors).

{{< /markdown >}}
{{< /variant >}}

## Fall back to another GPU type

A job that asks for scarce GPUs can wait in the queue for a long time. Set `timeout=flyte.Timeout(max_queued_time=...)` on the training task to bound the wait. When it expires, the driver catches `flyte.errors.MaxQueuedTimeExceededError` and calls the task again with `override(resources=...)` for the next GPU type on its list. See [Falling back when GPU capacity isn't available](../tasks/task-programming/error-handling#falling-back-when-gpu-capacity-isnt-available) for the full example.

{{< variant flyte >}}
{{< markdown >}}
> [!NOTE]
> Open-source Flyte enforces `max_queued_time` from v2.0.59; earlier releases never fail a queued task for exceeding it. On the open-source backend, a task that exceeds it fails with the
> base `flyte.errors.TaskTimeoutError`, not `MaxQueuedTimeExceededError`, so a driver that catches
> `MaxQueuedTimeExceededError` never runs this fallback. It applies only on a Union backend.
{{< /markdown >}}
{{< /variant >}}

## Reuse finished stages

A pipeline that fails at evaluation shouldn't retrain the model. Two features keep finished stages from running again:

- **Recovery** starts a new run from a failed one and reuses every action that succeeded. See [Recover a failed run](../tasks/task-deployment/recover-runs).
- **Caching** reuses a task's output in any later run with the same inputs and code. Set `cache="auto"` on data prep and training. See [Caching](../tasks/task-configuration/caching).

## Related

- [Retries and timeouts](../tasks/task-configuration/retries-and-timeouts)
- [Distributed LLM pretraining](../../tutorials/frontier-ai/distributed-pretraining/_index): checkpointing and fault tolerance for a multi-node pretraining run.
- [Fine-tuning a VLM](../../tutorials/computer-vision/qwen-vl-finetuning/_index): multi-node fine-tuning with recovery checkpoints.
- [Pre-training](./pretraining)
- [Post-training](./post-training)

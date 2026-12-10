---
title: flyte.errors
description: "Exceptions raised by Union."
icon: box-seam
version: 2.17.0
variants: +flyte +union
layout: py_api
---

# flyte.errors

Exceptions raised by Union.

These errors are raised when the underlying task execution fails, either because of a user error, system error or an
unknown error.
## Directory

### Classes

| Class | Description |
|-|-|
| [`OrgLimit`](../flyte.errors/orglimit) | The org limit a request was refused at, as the server reported it. |

### Errors

| Exception | Description |
|-|-|
| [`ActionAbortedError`](../flyte.errors/actionabortederror) | This error is raised when an action was aborted, externally. |
| [`ActionNotFoundError`](../flyte.errors/actionnotfounderror) | This error is raised when the user tries to access an action that does not exist. |
| [`AppleSiliconBridgeUnreachableError`](../flyte.errors/applesiliconbridgeunreachableerror) | Raised when a container cannot reach the devbox's host-side Apple Silicon bridge, or the bridge lost track of the workload's host process. |
| [`AppleSiliconDaemonOOMError`](../flyte.errors/applesilicondaemonoomerror) | Raised when the host process of an Apple Silicon workload (its code, or its MLX daemon) is killed for running out of memory. |
| [`AppleSiliconDaemonStartFailedError`](../flyte.errors/applesilicondaemonstartfailederror) | Raised when the host-side MLX daemon serving an Apple Silicon workload in container mode fails to start. |
| [`AppleSiliconError`](../flyte.errors/applesiliconerror) | Base class for errors of the devbox-local Apple Silicon accelerator, requested with `flyte.Resources(gpu="AppleSilicon")`. |
| [`AppleSiliconHostExecFailedError`](../flyte.errors/applesiliconhostexecfailederror) | Raised when an Apple Silicon workload could not run on the Mac: its environment could not be built (e.g. `uv` is missing, or a package has no macOS wheel), its entrypoint could not start, or the bridge refused it. |
| [`AppleSiliconModelNotFoundError`](../flyte.errors/applesiliconmodelnotfounderror) | Raised when the model an Apple Silicon workload asks the MLX daemon to serve cannot be found or loaded. |
| [`AppleSiliconNotAvailableError`](../flyte.errors/applesiliconnotavailableerror) | Raised when `gpu="AppleSilicon"` is requested anywhere but a devbox on an Apple Silicon Mac: another OS or architecture, a devbox started without `--apple-silicon`, or a remote cluster. |
| [`BaseRuntimeError`](../flyte.errors/baseruntimeerror) | Base class for all Union runtime errors. |
| [`CodeBundleError`](../flyte.errors/codebundleerror) | This error is raised when the code bundle cannot be created, for example when no files are found to bundle. |
| [`ConditionAlreadyExistsError`](../flyte.errors/conditionalreadyexistserror) | This error is raised when the user tries to create a condition that already exists within the action. |
| [`ConditionFailedError`](../flyte.errors/conditionfailederror) | This error is raised when a condition fails during execution. |
| [`ConditionNotFoundError`](../flyte.errors/conditionnotfounderror) | This error is raised when the user tries to access a condition that does not exist. |
| [`ConditionTimedoutError`](../flyte.errors/conditiontimedouterror) | This error is raised when a condition is not signaled within its specified timeout. |
| [`CustomError`](../flyte.errors/customerror) | This error is raised when the user raises a custom error. |
| [`DeadlineExceededError`](../flyte.errors/deadlineexceedederror) | This error is raised when a task does not finish within `flyte.Timeout.deadline`, across all attempts. |
| [`DeploymentError`](../flyte.errors/deploymenterror) | This error is raised when the deployment of a task fails, or some preconditions for deployment are not met. |
| [`EphemeralStorageLimitExceededError`](../flyte.errors/ephemeralstoragelimitexceedederror) | This error is raised when the underlying task execution fails because the task wrote more to local disk than an ephemeral storage limit allows, so its pod was evicted. |
| [`GPUFaultError`](../flyte.errors/gpufaulterror) | This error is raised when the backend attributed the task failure to a GPU or NVSwitch fault that the GPU health daemon observed on the node, such as an Xid 31 (a GPU memory page fault) or an Xid 79 (the GPU fell off the bus). |
| [`GPUFaultSystemError`](../flyte.errors/gpufaultsystemerror) | This error is raised when the GPU fault the backend attributed the failure to condemned the device or the node, for example an uncorrectable ECC error or a GPU that fell off the bus. |
| [`GPUFaultUserError`](../flyte.errors/gpufaultusererror) | This error is raised when the GPU fault the backend attributed the failure to was the workload's own doing, for example an out-of-bounds access that the driver reported as an Xid 31. |
| [`ImageBuildError`](../flyte.errors/imagebuilderror) | This error is raised when the image build fails. |
| [`ImagePullBackOffError`](../flyte.errors/imagepullbackofferror) | This error is raised when the image cannot be pulled. |
| [`InitializationError`](../flyte.errors/initializationerror) | This error is raised when the Union system is tried to access without being initialized. |
| [`InlineIOMaxBytesBreached`](../flyte.errors/inlineiomaxbytesbreached) | This error is raised when the inline IO max bytes limit is breached. |
| [`InvalidImageNameError`](../flyte.errors/invalidimagenameerror) | This error is raised when the image name is invalid. |
| [`InvalidPackageError`](../flyte.errors/invalidpackageerror) | Raised when an invalid system package is detected during image build. |
| [`LogsNotYetAvailableError`](../flyte.errors/logsnotyetavailableerror) | This error is raised when the logs are not yet available for a task. |
| [`MaxQueuedTimeExceededError`](../flyte.errors/maxqueuedtimeexceedederror) | This error is raised when a task waits longer than `flyte.Timeout.max_queued_time` before it starts running, e.g. because no node can satisfy its resource request. |
| [`MaxRuntimeExceededError`](../flyte.errors/maxruntimeexceedederror) | This error is raised when a task runs for longer than `flyte.Timeout.max_runtime`. |
| [`ModuleLoadError`](../flyte.errors/moduleloaderror) | This error is raised when the module cannot be loaded, either because it does not exist or because of a syntax error. |
| [`NodePressureEvictionError`](../flyte.errors/nodepressureevictionerror) | This error is raised when the underlying task execution fails because its pod was evicted from a node that ran low on memory or disk while the task was using more of that resource than it requested. |
| [`NonRecoverableError`](../flyte.errors/nonrecoverableerror) | Raised when an error is encountered that is not recoverable. |
| [`NotInTaskContextError`](../flyte.errors/notintaskcontexterror) | This error is raised when the user tries to access the task context outside of a task. |
| [`OOMError`](../flyte.errors/oomerror) | This error is raised when the underlying task execution fails because of an out-of-memory error. |
| [`OnlyAsyncIOSupportedError`](../flyte.errors/onlyasynciosupportederror) | This error is raised when the user tries to use sync IO in an async task. |
| [`OrgEntitlementRequiredError`](../flyte.errors/orgentitlementrequirederror) | This error is raised when the server refuses a request because the organization isn't entitled to a capability, for example a private control plane endpoint. |
| [`OrgLimitExceededError`](../flyte.errors/orglimitexceedederror) | This error is raised when the server refuses a request because the organization is at one of its limits, for example `max_actions_per_run` or `max_clusters`. |
| [`ParameterMaterializationError`](../flyte.errors/parametermaterializationerror) | This error is raised when the user tries to use a Parameter in an App, that has delayed Materialization, but the materialization fails. |
| [`PrimaryContainerNotFoundError`](../flyte.errors/primarycontainernotfounderror) | This error is raised when the primary container is not found. |
| [`RemoteTaskNotFoundError`](../flyte.errors/remotetasknotfounderror) | This error is raised when the user tries to access a task that does not exist. |
| [`RemoteTaskUsageError`](../flyte.errors/remotetaskusageerror) | This error is raised when the user tries to access a task that does not exist. |
| [`ResourceExhaustedError`](../flyte.errors/resourceexhaustederror) | This error is raised when the server refuses a request for now, for example because the organization is at its `max_concurrent_runs` or `max_queue_depth`: it succeeds once running work finishes. |
| [`RestrictedTypeError`](../flyte.errors/restrictedtypeerror) | This error is raised when the user uses a restricted type, for example current a Tuple is not supported for one value. |
| [`RetriesExhaustedError`](../flyte.errors/retriesexhaustederror) | This error is raised when the underlying task execution fails after all retries have been exhausted. |
| [`RuntimeDataValidationError`](../flyte.errors/runtimedatavalidationerror) | This error is raised when the user tries to access a resource that does not exist or is invalid. |
| [`RuntimeSystemError`](../flyte.errors/runtimesystemerror) | This error is raised when the underlying task execution fails because of a system error. |
| [`RuntimeUnknownError`](../flyte.errors/runtimeunknownerror) | This error is raised when the underlying task execution fails because of an unknown error. |
| [`RuntimeUserError`](../flyte.errors/runtimeusererror) | This error is raised when the underlying task execution fails because of an error in the user's code. |
| [`SlowDownError`](../flyte.errors/slowdownerror) | This error is raised when the user tries to access a resource that does not exist or is invalid. |
| [`SyncTaskCallInAsyncContextError`](../flyte.errors/synctaskcallinasynccontexterror) | This error is raised when a sync task is invoked in a blocking way (`task(...)`) from inside an async task. |
| [`TaskInterruptedError`](../flyte.errors/taskinterruptederror) | This error is raised when the underlying task execution is interrupted. |
| [`TaskTimeoutError`](../flyte.errors/tasktimeouterror) | This error is raised when a task exceeds one of its `flyte.Timeout` bounds. |
| [`TraceDoesNotAllowNestedTasksError`](../flyte.errors/tracedoesnotallownestedtaskserror) | This error is raised when the user tries to use a task from within a trace. |
| [`UnionRpcError`](../flyte.errors/unionrpcerror) | This error is raised when communication with the Union server fails. |

### Methods

| Method | Description |
|-|-|
| [`silence_polling_error()`](#silence_polling_error) | Suppress specific polling errors in the event loop. |


### Variables

| Property | Type | Description |
|-|-|-|
| `APPLE_SILICON_ERRORS_BY_CODE` | `dict` |  |
| `GPU_FAULT_CODES` | `tuple` |  |

## Methods

#### silence_polling_error()

```python
def silence_polling_error(
    loop,
    context,
)
```
Suppress specific polling errors in the event loop.


| Parameter | Type | Description |
|-|-|-|
| `loop` |  | |
| `context` |  | |


---
title: AutoPlaceEnvironment
description: "A task environment whose tasks find their own capacity across clusters before they run."
icon: braces
version: 2.17.0
variants: +flyte +union
layout: py_api
---

# AutoPlaceEnvironment

**Package:** `flyteplugins.autoplace`

A task environment whose tasks find their own capacity across clusters before they run.

Every task call from a parent task sends a capacity probe to each queue in `cluster_queues`. In
each cluster the probe asks the cloud for this environment's pod shape through the configured
`provider`; the first cluster to confirm wins, every other queue's request is withdrawn, and the
task runs there on the reserved machines. The shape comes from `resources`, so nothing about the
request is written by hand, and nothing about the cloud leaks into the task: the backend sees a
plain task with a queue and a pod template.

The only provider shipped today is `"gke"` (`flyteplugins.autoplace.gke.GKEFlexStart`: Dynamic
Workload Scheduler, flex-start with queued provisioning). Adding a cloud means implementing
`CapacityProvider`; nothing in this class changes.

```python
env = AutoPlaceEnvironment(
    name="train",
    resources=flyte.Resources(gpu="H100:8", cpu="32", memory="200Gi"),
    cluster_queues=["gke-europe-west4", "gke-us-central1", "gke-us-west1"],
    service_account="autoplace",
    provider=GKEFlexStart(max_run=timedelta(days=2)),   # or just provider="gke"
    search_deadline=timedelta(hours=6),
)

@env.task
async def train(data: str) -> str: ...

result = await train(data)   # from any task: searches, places, runs
```

The placed task's `max_queued_time` is capped at the provider's hold on reserved machines (GKE: 10
minutes) less two minutes, and its `deadline` at the provider's `max_run`. A task that misses the
hold fails with `NoCapacityError`.

Not supported in this version: `queue` (replaced by `cluster_queues`), `plugin_config` (it carries
the placement settings), a named `pod_template` (there is nothing to merge the placement into),
`reusable`.


## Parameters

```python
class AutoPlaceEnvironment(
    name: str,
    depends_on: List[Environment] = <factory>,
    pod_template: Optional[Union[str, PodTemplate]] = None,
    description: Optional[str] = None,
    secrets: Optional[SecretRequest] = None,
    env_vars: Optional[Dict[str, str]] = None,
    resources: Optional[Resources] = None,
    interruptible: bool = False,
    image: Union[str, Image, Literal['auto'], None] = 'auto',
    include: Tuple[str, ...] = <factory>,
    service_account: Optional[str] = None,
    cache: CacheRequest = 'disable',
    reusable: ReusePolicy | None = None,
    plugin_config: Optional[Any] = None,
    queue: Optional[str] = None,
    cluster_queues: Sequence[str],
    provider: Union[str, CapacityProvider] = 'gke',
    search_deadline: timedelta = datetime.timedelta(seconds=3600),
)
```
| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | |
| `depends_on` | `List[Environment]` | |
| `pod_template` | `Optional[Union[str, PodTemplate]]` | |
| `description` | `Optional[str]` | |
| `secrets` | `Optional[SecretRequest]` | |
| `env_vars` | `Optional[Dict[str, str]]` | |
| `resources` | `Optional[Resources]` | |
| `interruptible` | `bool` | |
| `image` | `Union[str, Image, Literal['auto'], None]` | |
| `include` | `Tuple[str, ...]` | |
| `service_account` | `Optional[str]` | Required. The Kubernetes service account the tasks, the probes and the releases run as, in every candidate cluster. The probes create and delete the cloud's capacity requests, so it needs the permissions the provider documents (for GKE, a `Role` on ProvisioningRequests and PodTemplates). |
| `cache` | `CacheRequest` | |
| `reusable` | `ReusePolicy \| None` | |
| `plugin_config` | `Optional[Any]` | |
| `queue` | `Optional[str]` | |
| `cluster_queues` | `Sequence[str]` | Queue names, one per candidate cluster, each routing to exactly that cluster: the probe and the placed task are sent to the same queue, so they must land in the same cluster. |
| `provider` | `Union[str, CapacityProvider]` | How capacity is reserved: a registered provider name (`"gke"`, the default) or a `CapacityProvider` instance, which is where provider-specific settings live (for GKE: `max_run`, `accelerator`). |
| `search_deadline` | `timedelta` | How long the search waits for a cluster to reserve the capacity; it is each probe's deadline. |

## Properties

| Property | Type | Description |
|-|-|-|
| `orchestrator` | `_OrchestratorNamespace` | Access the orchestrator namespace for creating orchestrator tasks. |
| `sandbox` | `_SandboxNamespace` | Access the sandbox namespace for creating sandboxed tasks. |
| `tasks` | `Dict[str, TaskTemplate]` | Get all tasks defined in the environment. |

## Methods

| Method | Description |
|-|-|
| [`add_dependency()`](#add_dependency) | Add one or more environment dependencies so they are deployed together. |
| [`clone_with()`](#clone_with) | Create a new `TaskEnvironment` that shares most settings with this one but differs in name and selected overrides. |
| [`from_task()`](#from_task) | Create a TaskEnvironment from a list of tasks. |
| [`task()`](#task) | Decorate a function to be a task. |


### add_dependency()

```python
def add_dependency(
    *env: Environment,
)
```
Add one or more environment dependencies so they are deployed together.

When you deploy this environment, any environments added via
`add_dependency` will also be deployed. This is an alternative to
passing `depends_on=[...]` at construction time, useful when the
dependency is defined after the environment is created.

Duplicate dependencies are silently ignored. An environment cannot
depend on itself.



| Parameter | Type | Description |
|-|-|-|
| `*env` | `Environment` | One or more `Environment` instances to add as dependencies. |

### clone_with()

```python
def clone_with(
    name: str,
    image: Optional[Union[str, Image, Literal['auto']]] = None,
    resources: Optional[Resources] = None,
    env_vars: Optional[Dict[str, str]] = None,
    secrets: Optional[SecretRequest] = None,
    depends_on: Optional[List[Environment]] = None,
    description: Optional[str] = None,
    interruptible: Optional[bool] = None,
    include: Optional[Tuple[str, ...]] = None,
    service_account: Optional[str] = None,
    **kwargs: Any,
) -> TaskEnvironment
```
Create a new `TaskEnvironment` that shares most settings with this one
but differs in name and selected overrides.

Use `clone_with` when you need several environments that share a common
base configuration (image, resources, secrets, etc.) but vary in one or
two settings, avoiding repetition.

```python
gpu_env = flyte.TaskEnvironment(
    name="gpu_env",
    image=my_image,
    resources=flyte.Resources(gpu="A100:1", memory="16Gi"),
)

# Same image and resources, different name and cache policy
gpu_env_cached = gpu_env.clone_with("gpu_env_cached", cache="auto")
```

Any parameter not explicitly passed inherits the value from the
original environment.



| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | Name for the new environment (required). |
| `image` | `Optional[Union[str, Image, Literal['auto']]]` | Override the container image. |
| `resources` | `Optional[Resources]` | Override compute resources. |
| `env_vars` | `Optional[Dict[str, str]]` | Override environment variables. |
| `secrets` | `Optional[SecretRequest]` | Override secrets. |
| `depends_on` | `Optional[List[Environment]]` | Override deployment dependencies. |
| `description` | `Optional[str]` | Override the description. |
| `interruptible` | `Optional[bool]` | Override the interruptible setting. |
| `include` | `Optional[Tuple[str, ...]]` | |
| `service_account` | `Optional[str]` | Override the Kubernetes service account. |
| `**kwargs` | `Any` | Additional `TaskEnvironment`-specific overrides (e.g., `cache`, `reusable`, `plugin_config`). |

### from_task()

```python
def from_task(
    name: str,
    *tasks: TaskTemplate,
    depends_on: Optional[List['Environment']] = None,
) -> TaskEnvironment
```
Create a TaskEnvironment from a list of tasks. All tasks should have the same image or no Image defined.
Similarity of Image is determined by the python reference, not by value.

If images are different, an error is raised. If no image is defined, the image is set to "auto".

For any other tasks that need to be use these tasks, the returned environment can be used in the `depends_on`
attribute of the other TaskEnvironment.



| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | The name of the environment. |
| `*tasks` | `TaskTemplate` | The list of tasks to create the environment from. |
| `depends_on` | `Optional[List['Environment']]` | Optional list of environments that this environment depends on. |

**Returns**

The created TaskEnvironment.


**Raises**

| Exception | Description |
|-|-|
| `ValueError` | If tasks are assigned to multiple environments or have different images. |

### task()

```python
def task(
    short_name: Optional[str] = None,
    prefix: Optional[str] = None,
    cache: CacheRequest | None = None,
    retries: Union[int, RetryStrategy] = 0,
    timeout: TimeoutType = 0,
    docs: Optional[Documentation] = None,
    pod_template: Optional[Union[str, PodTemplate]] = None,
    report: bool = False,
    interruptible: bool | None = None,
    max_inline_io_bytes: int = 10485760,
    queue: Optional[str] = None,
    service_account: Optional[str] = None,
    triggers: Tuple[Trigger, ...] | Trigger = (),
    links: Tuple[Link, ...] | Link = (),
    task_resolver: Any | None = None,
    entrypoint: bool = False,
    produces_artifacts: bool = False,
) -> Callable[[F], AsyncFunctionTaskTemplate[P, R, F]] | AsyncFunctionTaskTemplate[P, R, F]
```
Decorate a function to be a task.



| Parameter | Type | Description |
|-|-|-|
| `short_name` | `Optional[str]` | Optional friendly name for the task or action, used in parts of the UI (defaults to the function name). With `prefix`, it becomes `<prefix>-<short_name>`. Overriding `short_name` does not change the task's fully-qualified name. |
| `prefix` | `Optional[str]` | Optional prefix for the function name, so the task's fully-qualified name becomes `<env_name>.<prefix>-<function_name>` and its short name `<prefix>-<short_name>`. Use it to keep same-named functions from different modules apart while they share one environment (for example a reusable one). The name keeps a single `.`, between environment and task, so the prefix may not contain `.`: use letters, digits and underscores, separated by `-` (e.g. `"myproject-train"`). Use a fixed string rather than `__name__`: a module's `__name__` differs between `flyte run <file>`, a script run and the import inside the task container, which would give the task a different name in each. Note that a change of `prefix` invalidates the cache. |
| `cache` | `CacheRequest \| None` | Optional The cache policy for the task, defaults to auto, which will cache the results of the task. |
| `retries` | `Union[int, RetryStrategy]` | Number of user retries (`int`) or a `RetryStrategy` object. `RetryStrategy` accepts an optional `backoff=Backoff(base, factor, cap)` to pace retries exponentially and `on_system_error` to lower the number of retries the platform makes for its own failures. Defaults to `0` (no retries). |
| `timeout` | `TimeoutType` | Task timeout. Accepts a `timedelta`, an integer number of seconds, or a `Timeout` object carrying any combination of `max_runtime`, `max_queued_time`, and `deadline`. A bare `timedelta`/`int` is interpreted as `max_runtime`. A bound is treated as unlimited when unset (`None`) or zero (`0` / `timedelta(0)`); `timeout=0` is the default and means no time bound. |
| `docs` | `Optional[Documentation]` | Optional The documentation for the task, if not provided the function docstring will be used. |
| `pod_template` | `Optional[Union[str, PodTemplate]]` | Optional The pod template for the task, if not provided the default pod template will be used. |
| `report` | `bool` | Optional Whether to generate the html report for the task, defaults to False. |
| `interruptible` | `bool \| None` | Optional Whether the task is interruptible, defaults to environment setting. |
| `max_inline_io_bytes` | `int` | Maximum allowed size (in bytes) for all inputs and outputs passed directly to the task (e.g., primitives, strings, dicts). Does not apply to files, directories, or dataframes. Default is 10 MiB. |
| `queue` | `Optional[str]` | Optional queue name to use for this task. If not set, the environment's queue will be used. |
| `service_account` | `Optional[str]` | |
| `triggers` | `Tuple[Trigger, ...] \| Trigger` | Optional A tuple of triggers to associate with the task. This allows the task to be run on a schedule or in response to events. Triggers can be defined using the `flyte.trigger` module. |
| `links` | `Tuple[Link, ...] \| Link` | Optional A tuple of links to associate with the task. Links can be used to provide additional context or information about the task. Links should implement the `flyte.Link` protocol |
| `task_resolver` | `Any \| None` | Optional TaskResolver protocol to load tasks using custom policy. |
| `entrypoint` | `bool` | Optionally mark a task as an entrypoint task, defaults to False. This serves as a hint to the UI. |
| `produces_artifacts` | `bool` | Optional Whether the backend should extract artifact metadata stamped on this task's output literals (via `flyte.artifacts.new(...)`) and record them as generated artifacts on the action, defaults to False. |

**Returns:** A TaskTemplate that can be used to deploy the task.


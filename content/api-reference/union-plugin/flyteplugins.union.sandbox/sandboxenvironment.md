---
title: SandboxEnvironment
description: "Configuration for sandboxes opened with `session` or `connect`."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SandboxEnvironment

**Package:** `flyteplugins.union.sandbox`

Configuration for sandboxes opened with `session` or `connect`.

A sandbox has no container image: it boots Debian with Python on its own
disk. Set `base_disk` to start every new sandbox on a private copy of
a previously committed disk.

It is a flyte environment, so ``flyte deploy`` and a task environment's
``depends_on`` accept it; deploying it builds and registers nothing.


## Parameters

```python
class SandboxEnvironment(
    name: str,
    secrets: Optional[SecretRequest] = None,
    env_vars: Optional[Dict[str, str]] = None,
    resources: Optional[Resources] = None,
    network: Network = <factory>,
    max_duration: Duration = 3600,
    queue: str = '',
    labels: Optional[Dict[str, str]] = None,
    publish_on_exit: Union[bool, str] = False,
    disk_flush_interval: Optional[Duration] = None,
    runtime_class: RuntimeClass = 'microvm',
    base_disk: Optional[SandboxVolume] = None,
    mount_cache: bool = False,
)
```
| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | |
| `secrets` | `Optional[SecretRequest]` | |
| `env_vars` | `Optional[Dict[str, str]]` | |
| `resources` | `Optional[Resources]` | |
| `network` | `Network` | |
| `max_duration` | `Duration` | |
| `queue` | `str` | |
| `labels` | `Optional[Dict[str, str]]` | |
| `publish_on_exit` | `Union[bool, str]` | |
| `disk_flush_interval` | `Optional[Duration]` | |
| `runtime_class` | `RuntimeClass` | |
| `base_disk` | `Optional[SandboxVolume]` | |
| `mount_cache` | `bool` | |

## Methods

| Method | Description |
|-|-|
| [`add_dependency()`](#add_dependency) | Add one or more environment dependencies so they are deployed together. |
| [`clone_with()`](#clone_with) |  |
| [`connect()`](#connect) | Connect to the durable `Sandbox` named ``name``, creating it if needed. |
| [`session()`](#session) | Start an ephemeral sandbox and yield its `Sandbox`. |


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
    **kwargs: Any,
) -> Environment
```
| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | |
| `image` | `Optional[Union[str, Image, Literal['auto']]]` | |
| `resources` | `Optional[Resources]` | |
| `env_vars` | `Optional[Dict[str, str]]` | |
| `secrets` | `Optional[SecretRequest]` | |
| `depends_on` | `Optional[List[Environment]]` | |
| `description` | `Optional[str]` | |
| `**kwargs` | `Any` | |

### connect()

```python
def connect(
    name: str,
    create: bool = True,
    disk: SessionDisk = None,
    mounts: SessionMounts = None,
    snapshot: Optional[Union[SandboxSnapshot, SnapshotFuture]] = None,
    ready_timeout: Duration = 120,
    on_exit: OnExit = 'detach',
    keep: Duration = datetime.timedelta(seconds=600),
    on_phase: Optional[Callable[[_session.ConnectPhase], None]] = None,
) -> AsyncIterator[Sandbox]
```
Connect to the durable `Sandbox` named ``name``, creating it if needed.

Always uses a standalone sandbox (even when called inside a task, so
`labels` apply). ``name`` must be 1 to 30 characters from
letters, digits, ``.``, ``_``, and ``-``, unique within the configured
project and domain.

Behavior depends on the sandbox's current state:

- **Missing:** created using this environment, ``disk`` (or
  `base_disk`), and ``mounts``; ``sb.connected == "created"``.
- **Starting:** waited on until ready.
- **Running:** joined as is (``sb.connected == "attached"``).
- **Suspended (within ``keep``):** resumed in place with processes
  intact (``sb.connected == "resumed"``).
- **Ended (closed, past ``keep``, or past ``max_duration``):** starts a
  new run (``sb.generation`` increments, ``sb.connected == "restored"``)
  from its published disk, and memory too if it ended suspended.

An existing sandbox keeps its original resources, network, mounts, and
`Sandbox.base_disk`. If this environment's `base_disk`
differs from the existing sandbox's, a warning is logged.

Connected sandboxes always publish their disk when a run ends, under
``name`` (overriding `publish_on_exit`), so ``disk="scratch"``
raises `SandboxUsageError`.

``create=False`` only connects to an existing running or suspended
sandbox. It raises `SandboxNotFound` if none exists and
`SandboxSessionError` if it has ended. Cannot be combined with
``disk``, ``mounts``, or ``snapshot``.

``mounts`` applies only when creating a new sandbox; existing sandboxes
keep their mounts. Read-write mounts carry uncommitted writes forward
across runs of the same durable sandbox (without committing a new
version of the source volume). ``sb.mounts`` lists active mounts on
every connect.

``snapshot`` (a `SandboxSnapshot`, or a `SnapshotFuture`
whose save is awaited first; mutually exclusive
with ``disk``, ``mounts``, and ``create=False``) restores a newly
created sandbox from that snapshot with its memory, processes, and
mounts. The environment's CPU and memory must match ``snapshot.vcpus``
and ``snapshot.mem_mib``.

Exiting the ``async with`` block applies ``on_exit`` (unless the block
already closed, suspended, cancelled, or detached the sandbox):

- ``"detach"`` (default): disconnects and leaves the sandbox running.
- ``"suspend"``: pauses the sandbox for ``keep`` (seconds or
  ``timedelta``, at most 1 hour; ``0`` ends it once its snapshot is
  committed). If suspending fails, the sandbox is left running and
  ``sb.left == "suspend_failed"``.
- ``"close"``: closes the sandbox and waits for its run to finish.

Waits up to ``ready_timeout`` (seconds or ``timedelta``) before raising
`SandboxSessionError`. Outside the cluster, asking the control
plane which dataplane serves the sandbox is not bounded by it, though
the time it takes comes out of it. A failed connect only deletes a
sandbox it created itself, never a pre-existing one.

``on_phase``, if given, is called with a `ConnectPhase` on each
progress transition. It runs on the connect event loop and should
return immediately.


| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | |
| `create` | `bool` | |
| `disk` | `SessionDisk` | |
| `mounts` | `SessionMounts` | |
| `snapshot` | `Optional[Union[SandboxSnapshot, SnapshotFuture]]` | |
| `ready_timeout` | `Duration` | |
| `on_exit` | `OnExit` | |
| `keep` | `Duration` | |
| `on_phase` | `Optional[Callable[[_session.ConnectPhase], None]]` | |

### session()

```python
def session(
    name: str,
    disk: SessionDisk = None,
    mounts: SessionMounts = None,
    snapshot: Optional[Union[SandboxSnapshot, SnapshotFuture]] = None,
    ready_timeout: Duration = 120,
) -> AsyncIterator[Sandbox]
```
Start an ephemeral sandbox and yield its `Sandbox`.

The sandbox is yielded once ready and closed gracefully
(`Sandbox.close`) when the ``async with`` block exits. Raises
`SandboxSessionError` if it is not ready within
``ready_timeout`` (seconds or a ``timedelta``). Outside a task, asking
the control plane which dataplane serves the sandbox, once it is ready,
is not bounded by it.

Inside a task, the sandbox runs as a child action of the task. Outside
a task (in a script or app), it runs as a standalone sandbox (Flyte
must be initialized with a project and domain), and another process can
attach to it via ``connect(sb.name, create=False)`` while it runs.

``name`` is a non-empty label for what the sandbox is for (such as
``"build"`` or ``"test"``). Resuming a suspended sandbox in place keeps
its original name.

``disk`` sets the sandbox's own disk:

- ``None`` (default): a private copy of `base_disk`, or a fresh
  disk if `base_disk` is ``None``.
- A committed `SandboxVolume` (or a `SandboxSnapshot`,
  using its disk alone): a private copy of that disk; the source volume
  is unchanged.
- ``"scratch"``: a local disk that cannot be committed, forked,
  snapshotted, suspended, or published, and cannot be combined with
  ``mounts`` or ``disk_flush_interval``.

``mounts`` maps absolute mount paths to committed block volumes, for
example ``{"/data": ro_vol, "/ckpt": Mount(ckpt, mode="rw")}``. Each
mount is a private copy; read-only is the default. Writes to a
read-write mount are discarded on close, cancel, or failure unless you
call ``await sb.mounts[path].commit()``. At most 6 mounts are allowed
(at most 4 when ``mount_cache=True``, and none at, over, or under
``/cache``). For untrusted code, mount volumes read-only.

``snapshot`` (a `SandboxSnapshot` or `SnapshotFuture`,
mutually exclusive with ``disk``) restores disk, memory, and running
processes. It resumes the paused sandbox in place only when it was
suspended through this same ``SandboxEnvironment`` object in this
process and is still within its ``keep`` duration; otherwise it starts
a new sandbox restored from the snapshot. Restored processes see the
pause as a clock jump and lose open network connections. A snapshot
carries the mounts it was taken with; ``mounts`` may only repeat those
same paths in the same modes.


| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | |
| `disk` | `SessionDisk` | |
| `mounts` | `SessionMounts` | |
| `snapshot` | `Optional[Union[SandboxSnapshot, SnapshotFuture]]` | |
| `ready_timeout` | `Duration` | |


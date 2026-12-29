---
title: Sandbox
description: "A running sandbox, opened via ``env.session(name)`` or ``env.connect(name)``."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# Sandbox

**Package:** `flyteplugins.union.sandbox`

A running sandbox, opened via ``env.session(name)`` or ``env.connect(name)``.

Use `run` and `start` to execute commands, `fs` to access
files, and `commit`, `snapshot`, `suspend`, or
`fork` to save or copy state. Leaving an ``env.session`` block closes
the sandbox gracefully (`close`); leaving an ``env.connect`` block
applies its ``on_exit`` policy.


## Parameters

```python
class Sandbox(
    ready: Ready,
    client: SandboxClient,
    startup: SessionStartup,
    hint: str,
    env: Any = None,
    scratch: bool = False,
    mounts: Optional[Mapping[str, tuple[ROBlockVolume, MountMode]]] = None,
)
```
| Parameter | Type | Description |
|-|-|-|
| `ready` | `Ready` | |
| `client` | `SandboxClient` | |
| `startup` | `SessionStartup` | |
| `hint` | `str` | |
| `env` | `Any` | |
| `scratch` | `bool` | |
| `mounts` | `Optional[Mapping[str, tuple[ROBlockVolume, MountMode]]]` | |

## Properties

| Property | Type | Description |
|-|-|-|
| `mounts` | `Mapping[str, MountedVolume]` | Read-only mapping from mount path to `MountedVolume`.  Call ``await sb.mounts[path].commit()`` on a read-write mount to save changes as a new `ROBlockVolume`. |

## Methods

| Method | Description |
|-|-|
| [`cancel()`](#cancel) | Abort the sandbox immediately, killing running commands. |
| [`close()`](#close) | Close the sandbox gracefully. |
| [`commit()`](#commit) | Commit the sandbox's disk and return it as an immutable `SandboxVolume`. |
| [`detach()`](#detach) | Disconnect from an ``env.connect`` sandbox and leave it running. |
| [`fork()`](#fork) | Start a new ephemeral sandbox on a copy of this one, using the same `SandboxEnvironment`. |
| [`port_url()`](#port_url) | Return a URL for a server listening on ``127.0.0.1:<port>`` inside the sandbox. |
| [`process()`](#process) | Attach to a command started earlier with `start`, by its `Process.id`. |
| [`run()`](#run) | Run ``command`` to completion and return its `CommandResult`. |
| [`snapshot()`](#snapshot) | Capture the sandbox's disk, memory, processes, and mounts as a `SandboxSnapshot`. |
| [`start()`](#start) | Start ``command`` and return its `Process` immediately. |
| [`suspend()`](#suspend) | Pause the sandbox and return its `SandboxSnapshot` (disk, memory, processes, and mounts). |


### cancel()

```python
def cancel(
    reason: str = 'cancelled',
)
```
Abort the sandbox immediately, killing running commands.

Unlike `close`, this does not wait for commands to exit
gracefully or publish the disk. Discards a suspended sandbox that has
not yet been resumed. No-op if already closed or detached.


| Parameter | Type | Description |
|-|-|-|
| `reason` | `str` | |

### close()

```python
def close(
    grace: Duration = 10,
    wait: bool = False,
    commit: bool = False,
) -> Optional[SandboxVolume]
```
Close the sandbox gracefully.

Running commands receive SIGTERM, then SIGKILL after ``grace`` (seconds
or ``timedelta``, at most 60 seconds), and the disk is synced. Leaving
an ``env.session`` block calls this automatically; calling it again is a
no-op.

Returns once the sandbox has closed; pass ``wait=True`` to also wait for
the sandbox run to finish. If graceful close fails, the sandbox is
cancelled instead.

``commit=True`` commits the disk after commands exit, waits for the run
to finish, and returns the `SandboxVolume`. Raises
`SandboxUsageError` if already closed or started with
``disk="scratch"``. To save memory and running processes instead, use
`suspend`.


| Parameter | Type | Description |
|-|-|-|
| `grace` | `Duration` | |
| `wait` | `bool` | |
| `commit` | `bool` | |

### commit()

```python
def commit()
```
Commit the sandbox's disk and return it as an immutable `SandboxVolume`.

The sandbox keeps running (disk writes pause briefly during the commit).
Pass the returned volume to ``env.session(name, disk=...)``,
``env.connect(name, disk=...)``, or ``SandboxEnvironment(base_disk=...)``.
Does not commit mounted volumes (use ``sb.mounts[path].commit()``).
Raises `SandboxUsageError` for a sandbox started with
``disk="scratch"``.


### detach()

```python
def detach()
```
Disconnect from an ``env.connect`` sandbox and leave it running.

Subsequent calls on this handle raise `SandboxUsageError`; the
sandbox continues running until closed, suspended, or ``max_duration``.
Only valid for sandboxes opened with `SandboxEnvironment.connect`
(raises `SandboxUsageError` on `SandboxEnvironment.session`
sandboxes). No-op if already closed.


### fork()

```python
def fork(
    name: str,
    memory: bool = False,
    mounts: SessionMounts = None,
) -> AsyncIterator[Sandbox]
```
Start a new ephemeral sandbox on a copy of this one, using the same `SandboxEnvironment`.

Both sandboxes continue running independently. The child is closed when
the ``async with`` block exits:

```python
async with sb.fork("try-fix-1") as child:
    ...
```

By default (``memory=False``), the child boots fresh on a copy of this
sandbox's disk and mounted volumes (`mounts`) as they are at that
instant (without committing new versions of any mounted volume). Pass
``mounts=...`` to mount different volumes instead (``mounts={}`` mounts
none).

With ``memory=True``, the child is restored from a snapshot with the
same memory, running processes, and mounts as the parent. Open network
connections are closed, and copied processes share existing state such
as secrets or RNG state. Cannot be combined with ``mounts``.


| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | |
| `memory` | `bool` | |
| `mounts` | `SessionMounts` | |

### port_url()

```python
def port_url(
    port: int,
    scheme: str = 'http',
) -> str
```
Return a URL for a server listening on ``127.0.0.1:<port>`` inside the sandbox.

Pass ``scheme="ws"`` for WebSocket connections:

```python
await sb.start("chromium --headless=new --remote-debugging-port=9222 ...")
version = httpx.get(sb.port_url(9222) + "/json/version").json()
path = urlparse(version["webSocketDebuggerUrl"]).path
browser = await playwright.chromium.connect_over_cdp(sb.port_url(9222, scheme="ws") + path)
```

Inside the cluster, the returned URL works as is (treat it as sensitive
and do not expose it to untrusted clients). From outside the cluster,
requests to this URL must include your Union credentials. The URL
changes if the sandbox is restored on a new run.


| Parameter | Type | Description |
|-|-|-|
| `port` | `int` | |
| `scheme` | `str` | |

### process()

```python
def process(
    id: str,
) -> Process
```
Attach to a command started earlier with `start`, by its `Process.id`.

Replays up to the last 4 MiB of each output stream and continues stdin
from its current offset. Raises `SandboxProcessError` if no
command with that ``id`` exists (for example, it ended more than 10
minutes ago or the sandbox restarted without it).

Multiple clients may read output concurrently, but only one should write
to stdin at a time.


| Parameter | Type | Description |
|-|-|-|
| `id` | `str` | |

### run()

```python
def run(
    command: str | Sequence[str],
    env: Optional[Mapping[str, str]] = None,
    cwd: str = '.',
    timeout: Optional[Duration] = None,
    check: bool = True,
    input: Optional[Union[bytes, str]] = None,
) -> CommandResult
```
Run ``command`` to completion and return its `CommandResult`.

``command`` may be a shell string (``"pip install -r req.txt && pytest"``)
or a sequence of arguments (``["python", "main.py", user_input]``),
which is shell-quoted so each argument is passed literally without shell
expansion. Starts in ``cwd`` (relative paths resolve under ``/work``),
merges ``env`` into the environment, and stops the command after
``timeout`` (seconds or a ``timedelta``).

A nonzero exit raises `SandboxCommandFailed` (carrying the
result) unless ``check=False``. Exceeding ``timeout`` raises
`SandboxCommandTimedOut`.

Cancelling the call kills the command; a concurrent snapshot or suspend
also stops in-flight `run` calls. Use `start` for commands
that should outlive those.

Pass ``input`` (``str`` as UTF-8, or ``bytes``) to feed stdin; without
it, stdin is empty.


| Parameter | Type | Description |
|-|-|-|
| `command` | `str \| Sequence[str]` | |
| `env` | `Optional[Mapping[str, str]]` | |
| `cwd` | `str` | |
| `timeout` | `Optional[Duration]` | |
| `check` | `bool` | |
| `input` | `Optional[Union[bytes, str]]` | |

### snapshot()

```python
def snapshot(
    wait: bool = True,
) -> Union[SandboxSnapshot, SnapshotFuture]
```
Capture the sandbox's disk, memory, processes, and mounts as a `SandboxSnapshot`.

The sandbox pauses briefly during capture and then keeps running. Pass
``wait=False`` to return a `SnapshotFuture` as soon as the
sandbox resumes running while the commit finishes in the background
(``await fut.wait()`` yields the `SandboxSnapshot`).

Taking a snapshot resets connections: open network connections inside
the sandbox close and in-flight `run` calls are cut; commands
started with `start` continue running. Raises
`SandboxUsageError` for a sandbox started with ``disk="scratch"``.


| Parameter | Type | Description |
|-|-|-|
| `wait` | `bool` | |

### start()

```python
def start(
    command: str | Sequence[str],
    env: Optional[Mapping[str, str]] = None,
    cwd: str = '.',
    timeout: Optional[Duration] = None,
    stdin: bool = False,
    tty: Optional[Tty] = None,
    id: Optional[str] = None,
) -> Process
```
Start ``command`` and return its `Process` immediately.

``command`` may be a shell string or a sequence of arguments (which are
shell-quoted so each argument is passed literally without shell
expansion). Stream output with ``async for line in p.stdout`` and await
completion with ``await p.wait()``.

A started command keeps running if the connection drops or across a
snapshot or suspend. After a suspend and resume, the old ``Process``
handle is closed, but the command keeps running and can be reattached
via `process` using its `Process.id`.

- ``stdin=True`` enables writing to ``p.stdin``. Leaving
  ``async with p.stdin as stdin:`` closes stdin (EOF). Without
  ``stdin`` or ``tty``, stdin is empty.
- ``tty=sandbox.Tty(rows, cols)`` attaches a terminal. Output is merged
  on ``p.stdout`` (read with ``async for chunk in p.stdout.chunks()``),
  input is written to ``p.stdin`` (``b"\x03"`` sends Ctrl-C), and
  ``await p.resize(rows, cols)`` updates the terminal size.
- ``await p.signal(signal.SIGTERM)`` sends a signal to the command.
- ``id`` assigns an identifier (`Process.id`; random by default)
  so callers can reattach with `process`. If the sandbox already
  has a command with that ``id`` (running, or ended within the last 10
  minutes), that existing command is returned and ``command`` is **not**
  started. Call `process` first if you only want to check for an
  existing command.


| Parameter | Type | Description |
|-|-|-|
| `command` | `str \| Sequence[str]` | |
| `env` | `Optional[Mapping[str, str]]` | |
| `cwd` | `str` | |
| `timeout` | `Optional[Duration]` | |
| `stdin` | `bool` | |
| `tty` | `Optional[Tty]` | |
| `id` | `Optional[str]` | |

### suspend()

```python
def suspend(
    keep: Duration = datetime.timedelta(seconds=600),
    wait: bool = True,
) -> Union[SandboxSnapshot, SnapshotFuture]
```
Pause the sandbox and return its `SandboxSnapshot` (disk, memory, processes, and mounts).

The sandbox stays paused for up to ``keep`` (seconds or ``timedelta``,
default 10 minutes, at most 1 hour), bounded by ``max_duration``.
Passing ``keep=0`` ends the sandbox as soon as its snapshot is
committed. Leaving the ``async with`` block afterward does nothing more;
`cancel` discards a paused sandbox that has not yet been resumed.

For an ``env.session`` sandbox, ``env.session(name, snapshot=snap)``
resumes the paused sandbox in place only when called on the same
``SandboxEnvironment`` object in this process while still within
``keep``; otherwise it starts a new sandbox restored from the snapshot.
For an ``env.connect`` sandbox, ``env.connect(name)`` resumes it in
place within ``keep`` from any process.

Pass ``wait=False`` to return a `SnapshotFuture` as soon as the
sandbox is paused. Passing that future to
``env.session(name, snapshot=fut)`` can resume in place without waiting
for the commit to finish. ``await fut.wait()`` returns the committed
`SandboxSnapshot`.

Resumed processes experience the pause as a clock jump, open network
connections close, in-flight `run` calls are cut, and existing
`Process` handles close (their commands keep running and can be
reattached via `process`). Raises `SandboxUsageError` if
already closed or started with ``disk="scratch"``.


| Parameter | Type | Description |
|-|-|-|
| `keep` | `Duration` | |
| `wait` | `bool` | |


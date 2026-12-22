---
title: flyteplugins.union.sandbox
description: "Sandboxes for running untrusted or interactive code on Union."
icon: box-seam
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# flyteplugins.union.sandbox

Sandboxes for running untrusted or interactive code on Union.

> [!NOTE]
> Sandboxes must be enabled for your Union dataplane. Ask your Union.ai team.

What a sandbox is
-----------------

A sandbox is an isolated environment: a microVM (the default) or a gVisor
sandbox (``runtime_class="gvisor"``). You run commands in it and read or write
its files. Code inside cannot reach your task, cluster, or secrets unless you
pass them in.

A sandbox has no container image. It boots Debian with Python on its own disk.
To pre-install packages or tools, install them in one sandbox, save its disk
(``sb.commit()`` or ``publish_on_exit``), and pass it as
``SandboxEnvironment(base_disk=disk)``.

There are two ways to open a sandbox:

- ``env.session(name)`` is **ephemeral**: a new sandbox for one ``async with``
  block, closed when the block ends. ``name`` labels what it is for.
- ``env.connect(name)`` is **durable**: the sandbox with that exact name,
  created if it does not exist. Any process can reconnect by name, and it
  outlives the ``async with`` block by default.

Import everything from this module:

```python
from flyteplugins.union import sandbox
```

Quick start
-----------

Define a `SandboxEnvironment`, then open a sandbox with
``env.session(name)``:

```python
import flyte
from flyteplugins.union import sandbox

code_runner = sandbox.SandboxEnvironment(
    name="code-runner",
    secrets=[flyte.Secret(key="openai", as_env_var="OPENAI_API_KEY")],
    network=sandbox.Network.internet(),
)
agent_env = flyte.TaskEnvironment(name="agent")

@agent_env.task
async def agent() -> str:
    async with code_runner.session("hello") as sb:
        await sb.fs.write_text("main.py", "print(6 * 7)")  # relative to /work
        r = await sb.run("python main.py")  # raises SandboxCommandFailed if nonzero
        return r.stdout  # "42\n"
```

What do you want to do?
-----------------------

| You want to | Call |
|-|-|
| Open a sandbox for one block of code | ``async with env.session(name) as sb`` |
| Reconnect to a named sandbox later | ``async with env.connect(name) as sb`` |
| Run a command and wait for it | ``await sb.run("pytest -q")`` |
| Stream a running command's output | ``p = await sb.start(cmd)``; ``async for line in p.stdout`` |
| Read, write, or copy files | ``sb.fs.read_text``, ``sb.fs.write_text``, ``sb.fs.upload`` |
| Save the sandbox's disk | ``disk = await sb.commit()`` |
| Start a sandbox from a saved disk | ``env.session(name, disk=disk)`` |
| Start every sandbox from a prepared disk | ``SandboxEnvironment(base_disk=disk)`` |
| Save disk, memory, and running processes | ``snap = await sb.snapshot()`` |
| Pause now and resume later | ``snap = await sb.suspend()`` |
| Resume from a pause or snapshot | ``env.session(name, snapshot=snap)`` |
| Try something on a copy | ``async with sb.fork("try-1") as child`` |
| Mount block volumes | ``env.session(name, mounts={"/data": vol})`` |
| Keep package and build caches off the disk | ``SandboxEnvironment(mount_cache=True)`` |

Running commands
----------------

- ``await sb.run(command)`` runs to completion and returns a
  `CommandResult` (``exit_code``, ``stdout``, ``stderr``, ``duration``).
  A string runs in a shell; a list of strings is shell-quoted so arguments pass
  literally without shell expansion. Nonzero exit raises
  `SandboxCommandFailed` (pass ``check=False`` to return the result),
  exceeding ``timeout`` raises `SandboxCommandTimedOut`, cancelling kills
  the command, and ``input=...`` sends stdin.
- ``p = await sb.start(command)`` returns a `Process` right away. Stream
  lines with ``async for line in p.stdout`` and await exit with
  ``await p.wait()``. Started commands survive disconnects, snapshots, and
  suspends.

  - ``stdin=True`` enables writing to ``p.stdin`` (leaving
    ``async with p.stdin as stdin:`` sends EOF).
  - ``tty=sandbox.Tty(30, 120)`` attaches a terminal (stream with
    ``p.stdout.chunks()``, write to ``p.stdin``, resize with ``p.resize``).
  - ``await p.signal(signal.SIGTERM)`` sends a signal.
  - ``id="my-cmd"`` names the command for ``await sb.process("my-cmd")``. If a
    command with that ``id`` is running or ended within 10 minutes, ``start()``
    returns it and does **not** start ``command``.

- ``sb.port_url(port)`` returns a URL for ``127.0.0.1:<port>`` inside the
  sandbox (``scheme="ws"`` for WebSockets). Inside the cluster it works as is;
  from outside the cluster requests need your Union credentials.

Durations (``max_duration``, ``ready_timeout``, ``timeout``, ``keep``,
``grace``, ``disk_flush_interval``) accept seconds or a ``timedelta``.

Files
-----

``sb.fs`` provides ``read_bytes``, ``write_bytes``, ``read_text``,
``write_text``, ``ls``, ``stat``, ``exists``, ``mkdir``, ``rm``, ``upload``,
``download``, ``upload_dir``, and ``download_dir``. Relative paths resolve
under ``/work``. Writing a file creates missing parent directories. Refused
file calls raise ``FileNotFoundError``, ``PermissionError``,
``FileExistsError``, or ``OSError``.

Saving and restoring
--------------------

- **Disk only:** ``disk = await sb.commit()`` returns an immutable
  `SandboxVolume`; ``sb.close(commit=True)`` closes and commits in one
  step. Pass ``disk=disk`` (or a `SandboxSnapshot` for its disk alone)
  to start on a private copy. Pass ``disk="scratch"`` to ``env.session`` for a
  local disk that cannot be committed, forked, or published.
- **Disk, memory, and processes:** ``snap = await sb.snapshot()`` captures live
  state; ``snap = await sb.suspend(keep=...)`` pauses the sandbox (default 10
  minutes) and returns its `SandboxSnapshot`. Pass ``wait=False`` to get
  a `SnapshotFuture` as soon as the capture pauses.
- **Resuming:** ``env.session(name, snapshot=snap_or_fut)`` resumes in place
  only when suspended through the same ``SandboxEnvironment`` object in this
  process and still within ``keep``; otherwise it starts a new sandbox from the
  snapshot. Processes see a clock jump and open network connections close.
- **Forking:** ``async with sb.fork(name) as child`` copies disk and mounts
  (``memory=True`` copies memory and running processes too).
- **Publishing and base disks:** ``publish_on_exit=True`` (or an artifact name)
  publishes each sandbox's disk on normal exit. Load it with
  ``await SandboxVolume.from_artifact(name)`` and pass it as
  ``SandboxEnvironment(base_disk=disk)``. ``disk_flush_interval`` flushes disk
  writes periodically to speed up the final commit.

Mounting volumes
----------------

Mount committed block volumes (``ROBlockVolume``) alongside the sandbox's disk:

```python
async with env.session("train", mounts={
    "/data": dataset,                         # read-only (default)
    "/ckpt": sandbox.Mount(ckpt, mode="rw"),  # read-write
}) as sb:
    await sb.run("python train.py --data /data --out /ckpt")
    new_ckpt = await sb.mounts["/ckpt"].commit()  # new ROBlockVolume
```

- Every mount is a private copy; the source volume never changes.
- Writes to a read-write mount are discarded on close, cancel, or failure
  unless you call ``await sb.mounts[path].commit()``. ``sb.commit()`` commits
  only the sandbox's own disk.
- Snapshots, suspends, forks, and durable sandboxes across runs preserve mounts
  automatically. ``sb.fork(name, mounts=...)`` replaces them on a disk fork.
- **Security:** A read-write volume committed from untrusted code holds a
  filesystem that code wrote. Mount volumes read-only for untrusted code, and
  do not mount volumes written by untrusted code in trusted environments.
- From a terminal: ``flyte connect sandbox NAME --mount PATH=VOLUME``.

Cache disk
----------

``SandboxEnvironment(mount_cache=True)`` mounts an unpersisted cache disk at
``/cache`` (`CACHE_PATH`) and sets cache environment variables for common
tools (pip, uv, Poetry, Hugging Face, PyTorch, npm, Yarn, Bun, Go, ccache,
sccache, ``XDG_CACHE_HOME``). Your ``env_vars`` take precedence. The cache is
never uploaded by ``commit()`` or ``publish_on_exit``, starts empty on new
sandboxes and disk forks, and requires ``runtime_class="microvm"``.

Reconnecting by name
--------------------

``env.connect(name)`` finds or creates a durable sandbox with that exact name:

```python
async with env.connect("agent-7", on_exit="suspend", keep=timedelta(minutes=30)) as sb:
    print(sb.connected, sb.generation)  # "created", 0 on first call
    await sb.run("git clone ... /work/repo")

async with env.connect("agent-7") as sb:  # "resumed" within keep
    await sb.run("cd /work/repo && make test")
```

- ``sb.connected`` is ``"created"``, ``"attached"`` (already running),
  ``"resumed"`` (was suspended), or ``"restored"`` (started a new run after the
  previous run ended, incrementing ``sb.generation``).
- An existing sandbox keeps its original settings and ``sb.base_disk``.
- Leaving the block applies ``on_exit``: ``"detach"`` (default, leaves it
  running), ``"suspend"`` (pauses for ``keep``), or ``"close"`` (ends it).
  ``sb.left`` records the outcome. Call ``await sb.detach()`` to disconnect
  early (only valid on ``env.connect`` sandboxes).
- ``env.connect(name, create=False)`` only connects to a running or suspended
  sandbox; it raises `SandboxNotFound` if missing.
- Connected sandboxes always publish their disk on exit under their own name so
  later runs can restore from it, so ``disk="scratch"`` is not allowed.
- CLI: ``flyte connect sandbox NAME``, ``flyte get sandbox [NAME]``,
  ``flyte suspend sandbox NAME``, ``flyte delete sandbox NAME``, and
  ``flyte fork sandbox SOURCE NAME``.

Outside a task
--------------

Both ``env.session(name)`` and ``env.connect(name)`` work in scripts and apps.
Initialize Flyte with a project and domain first (for example
``flyte.init_from_config()`` or ``flyte.init_in_cluster()``).
``SandboxEnvironment.labels`` applies to standalone sandboxes—that is,
``env.session`` outside a task, and ``env.connect`` everywhere (including
inside a task). Use ``flyteplugins.union.remote.Sandbox`` to inspect sandboxes
without connecting (``get``, ``current``, ``watch``, ``listall``, ``delete``).

Errors
------

All sandbox errors are exported here and in ``flyteplugins.union.errors``:

- `SandboxUsageError` (also a ``ValueError``): invalid argument, bad
  path or mount, or call on a closed or suspended sandbox.
- `SandboxSessionError`: the sandbox could not be started or reached.
  Subclasses: `SandboxNotFound` (no sandbox with that name),
  `SandboxSessionEnded` (the sandbox ended, timed out, or was aborted),
  and `SandboxProcessError` (a command stream broke or no command has
  that ``id``).
- `SandboxCommandFailed`: a command exited nonzero (``check=True``).
  Subclass: `SandboxCommandTimedOut`.

Not supported yet
-----------------

- **GPU, disk, and shm resources:** ``resources`` supports ``cpu`` and
  ``memory`` only (default 1 vCPU, 1 GiB). Setting ``gpu``, ``disk``, or
  ``shm`` raises `SandboxUsageError`.
- **Pod settings:** sandboxes are not pods, so pod templates, service accounts,
  and container images do not apply.
- **Volume expiration and idle timeouts:** ``SandboxVolume.expires_at`` is
  unused; sandboxes live until closed, suspended, or ``max_duration``.
- **Direct** ``flyte.io.File`` / ``Dir`` **staging:** copy files with ``sb.fs``.
- **Reaching an in-task** ``env.session`` **from outside the cluster:** use
  ``env.connect(name)`` instead.

Limits
------

- **File copy:** 512 MiB per file (``write_bytes`` / ``upload``).
- **Mounts:** at most 6 (at most 4 with ``mount_cache=True``, none at, over, or
  under ``/cache``).
- **Suspend keep:** at most 1 hour (default 10 minutes), bounded by
  ``max_duration`` (default 1 hour).
- **Close grace:** at most 60 seconds (default 10 seconds).
- **Command output:** up to 64 MiB per stream (tail); ``sb.process(id)``
  replays up to the last 4 MiB per stream; finished command IDs stay attachable
  for 10 minutes.
- **Durable names:** ``env.connect`` names are 1-30 characters (letters,
  digits, ``.``, ``_``, ``-``).
## Directory

### Classes

| Class | Description |
|-|-|
| [`CommandResult`](../flyteplugins.union.sandbox/commandresult) | Result of a finished command from `Sandbox.run` or `Process.wait`. |
| [`ConnectPhase`](../flyteplugins.union.sandbox/connectphase) | Progress event passed to the ``on_phase`` callback of `SandboxEnvironment.connect`. |
| [`FileEntry`](../flyteplugins.union.sandbox/fileentry) | Metadata for a single entry returned by `FileSystem.ls` or `FileSystem.stat`. |
| [`FileSystem`](../flyteplugins.union.sandbox/filesystem) | File operations inside a sandbox (``sb.fs``). |
| [`Mount`](../flyteplugins.union.sandbox/mount) | A block volume mounted in a sandbox: ``mounts={"/data": Mount(vol, mode="rw")}``. |
| [`MountedVolume`](../flyteplugins.union.sandbox/mountedvolume) | A block volume mounted in a running sandbox (``sb.mounts[path]``). |
| [`Network`](../flyteplugins.union.sandbox/network) | Outbound network policy for a sandbox. |
| [`Process`](../flyteplugins.union.sandbox/process) | A running command returned by `Sandbox.start` or `Sandbox.process`. |
| [`Sandbox`](../flyteplugins.union.sandbox/sandbox) | A running sandbox, opened via ``env.session(name)`` or ``env.connect(name)``. |
| [`SandboxEnvironment`](../flyteplugins.union.sandbox/sandboxenvironment) | Configuration for sandboxes opened with `session` or `connect`. |
| [`SandboxSnapshot`](../flyteplugins.union.sandbox/sandboxsnapshot) | A sandbox's disk, memory, running processes, and mounts captured with ``sb.snapshot()`` or ``sb.suspend()``. |
| [`SandboxVolume`](../flyteplugins.union.sandbox/sandboxvolume) | An immutable sandbox disk committed with ``sb.commit()`` or ``sb.close(commit=True)``. |
| [`SessionStartup`](../flyteplugins.union.sandbox/sessionstartup) | Timing breakdown for starting and connecting to a sandbox, in seconds (``sb.startup``). |
| [`SnapshotFuture`](../flyteplugins.union.sandbox/snapshotfuture) | Handle for an in-progress snapshot from ``sb.snapshot(wait=False)`` or ``sb.suspend(wait=False)``. |
| [`Tty`](../flyteplugins.union.sandbox/tty) | Terminal configuration for `Sandbox.start` (``tty=Tty(rows, cols)``). |

### Errors

| Exception | Description |
|-|-|
| [`SandboxCommandFailed`](../flyteplugins.union.sandbox/sandboxcommandfailed) | A command exited with a nonzero status when ``check=True`` (the default). |
| [`SandboxCommandTimedOut`](../flyteplugins.union.sandbox/sandboxcommandtimedout) | A command exceeded its ``timeout`` and was stopped. |
| [`SandboxNotFound`](../flyteplugins.union.sandbox/sandboxnotfound) | No sandbox with that name exists (raised by ``env.connect(..., create=False)``). |
| [`SandboxProcessError`](../flyteplugins.union.sandbox/sandboxprocesserror) | A command's stream broke or ended abnormally, or the sandbox has no command with that ``id``. |
| [`SandboxSessionEnded`](../flyteplugins.union.sandbox/sandboxsessionended) | A call failed because the sandbox ended (for example, it was lost, ran past ``max_duration``, or was aborted). |
| [`SandboxSessionError`](../flyteplugins.union.sandbox/sandboxsessionerror) | A sandbox could not be started, reached, or resumed. |
| [`SandboxUsageError`](../flyteplugins.union.sandbox/sandboxusageerror) | Invalid argument or disallowed operation on a sandbox (for example, bad options or calling a closed sandbox). |

### Variables

| Property | Type | Description |
|-|-|-|
| `CACHE_PATH` | `str` |  |


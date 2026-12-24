---
title: Limits and errors
description: What a Sandbox VM's machine looks like, what sandboxes don't support, and the errors they raise.
weight: 12
variants: -flyte +union
---

# Limits and errors

## The machine

| | |
| --- | --- |
| Operating system | Debian 13, running as root, with Python, `apt-get`, and `pip` |
| Not installed | `curl`, `git`, `sudo`. Install them with `apt-get`. |
| CPU and memory | 1 vCPU and 1 GiB by default. Set with `resources`. |
| Disk | 8 GiB by default, of which about 7.8 GiB is usable. The size is a setting of the node pool, not a fixed limit: ask your Union.ai solutions team for larger disks. For more room in one sandbox, mount a block volume: see [Change the disk size](./configure#change-the-disk-size). One command may write a file of at most 4 GiB. |
| Working directory | `/work`. Relative paths in `sb.fs` and `cwd` are under it. |
| File transfers | At most 512 MiB per file through `sb.fs` |
| Command output kept | The last 64 MiB of stdout and of stderr per command |
| cgroups | Not mounted. Mount `cgroup2` yourself if a program needs it, such as a Docker daemon. |

A microVM has its own kernel, so it can run software a container usually cannot, such as a Docker daemon of its own. A gVisor sandbox cannot: use `runtime_class="microvm"` for Docker, kernel modules, and mounts. See [Choose a runtime](./runtimes). Docker's `overlay2` driver needs a disk image of its own to live on, because the root disk is an overlay. The kernel has no nftables, so a Docker daemon must use iptables.

## Not supported

`SandboxEnvironment` raises an error when you create it with these, rather than ignoring them:

- **Custom images** (`image=`). A session runs the platform's base image. Install what it needs at runtime and commit the disk. See [Save and fork disks](./persist-and-fork). Passing `image=` raises `TypeError`.
- **GPU, disk, and shm resources.** A VM is sized by `cpu` and `memory` only. They raise `SandboxUsageError`, a `ValueError`.
- **Pod and task settings**: `pod_template`, `service_account`, `interruptible`, `include`, `depends_on`, and `description`. A session is a microVM, not a pod. Passing any of them raises `TypeError`.

These are not available:

- **An idle timeout.** A session lives until its block exits or it reaches `max_duration`.
- **Passing `flyte.io.File` or `flyte.io.Dir` into a sandbox directly.** Download them in the task and copy them with `sb.fs`. See [Work with files](./files).
- **Reaching a task's session from outside the cluster.** A script outside the cluster can only reach sessions it started or connected to.
- **Mounting a volume in a running session.** Volumes are named when a session starts. See [Mount volumes](./volumes).
- **Removing disks by age.** Nothing deletes a committed or published disk when it gets old. See [Save and fork disks](./persist-and-fork#disks-are-not-removed-by-age).

## Full nodes

A session goes to one of the microVM nodes in your cluster. When every node is full, the session waits in the queue until a node has room. If it isn't ready within `ready_timeout`, it fails with a `SandboxSessionError`.

Ask your Union.ai solutions team to size your microVM node pool for your peak number of concurrent sessions.

## Errors

All are in `flyteplugins.union.sandbox`. Each is a Flyte user error: a task that lets one escape fails as its own error, and isn't retried as a system failure.

| Error | Raised when |
| --- | --- |
| `SandboxSessionError` | A session could not start, was not ready within `ready_timeout`, or ended before it was ready. Also raised by `env.connect(name, create=False)` when the sandbox has ended. |
| `SandboxNotFound` | `env.connect(name, create=False)` found no sandbox of that name. A subclass of `SandboxSessionError`. |
| `SandboxSessionEnded` | A call failed because the session had ended: its VM was lost, it reached `max_duration`, or it was cancelled. The message says which. A subclass of `SandboxSessionError`. |
| `SandboxCommandFailed` | A command run with `sb.run()` or waited on with `p.wait()` exited nonzero and `check` was on. `.result` is its `CommandResult`. |
| `SandboxCommandTimedOut` | A command ran past its `timeout`. A subclass of `SandboxCommandFailed`. |
| `SandboxUsageError` | A session was used in a way that can't work: after its block ended, while suspended, committing a `disk="scratch"` session, or a `mounts=` that can't be mounted. Also a `ValueError`. |
| `SandboxProcessError` | A started command could not be reattached with `sb.process(id)`, for example because it ended more than 10 minutes ago. Also raised by `sb.start()` with `stdin` or `tty`, or by `sb.process(id)`, on a microVM node that predates those features: ask your Union.ai solutions team to update the node pool. A subclass of `SandboxSessionError`. |

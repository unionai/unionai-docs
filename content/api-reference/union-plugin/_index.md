---
title: Union plugin
description: "Union SDK - Proprietary extensions for Flyte."
icon: book
version: 0.27.0
variants: -flyte +union
layout: py_api
weight: 5
---

# Union plugin



## Directory

### Classes

| Class | Description |
|-|-|
| [`flyteplugins.union.ForkPlan`](flyteplugins.union/forkplan) | What a fork of *source_run* would reuse, as of *as_of*. |
| [`flyteplugins.union.PlannedAction`](flyteplugins.union/plannedaction) | One source-run action, as a fork plan sees it. |
| [`flyteplugins.union.factory.Factory`](flyteplugins.union.factory/factory) | A set of builds. |
| [`flyteplugins.union.factory.TimeRange`](flyteplugins.union.factory/timerange) | A trailing window, relative to the consumer's own time value, ending at that value. |
| [`flyteplugins.union.io.ActionRef`](flyteplugins.union.io/actionref) | Provenance: the action (one task execution within a run) that produced a particular `Volume` version, plus the output slot it was returned as. |
| [`flyteplugins.union.io.BlockVolume`](flyteplugins.union.io/blockvolume) | A writable Volume whose content is one ext4 filesystem image. |
| [`flyteplugins.union.io.ROBlockVolume`](flyteplugins.union.io/roblockvolume) | An immutable version of a `BlockVolume` -- what its `commit` and `finalize` return, and what a downstream task receives. |
| [`flyteplugins.union.io.ROVolume`](flyteplugins.union.io/rovolume) | Immutable, versioned volume — PRD §Core Concepts. |
| [`flyteplugins.union.io.RWVolume`](flyteplugins.union.io/rwvolume) | Mutable working copy — PRD §Core Concepts. |
| [`flyteplugins.union.io.Volume`](flyteplugins.union.io/volume) | A persistent volume identified by its metadata index. |
| [`flyteplugins.union.remote.ApiKey`](flyteplugins.union.remote/apikey) | Represents a Union API Key (OAuth Application). |
| [`flyteplugins.union.remote.Assignment`](flyteplugins.union.remote/assignment) | Represents role/policy assignments for an identity. |
| [`flyteplugins.union.remote.Cluster`](flyteplugins.union.remote/cluster) | Represents a Union cluster. |
| [`flyteplugins.union.remote.ClusterConfig`](flyteplugins.union.remote/clusterconfig) | The tracked ConfigMaps of a single cluster. |
| [`flyteplugins.union.remote.ClusterPool`](flyteplugins.union.remote/clusterpool) | Represents a Union cluster pool — the configuration shared by its member clusters. |
| [`flyteplugins.union.remote.Environment`](flyteplugins.union.remote/environment) | One environment version with its full spec, scaling and per-cluster status snapshots. |
| [`flyteplugins.union.remote.EnvironmentVersion`](flyteplugins.union.remote/environmentversion) | One environment version as returned by the list call: its summary and per-cluster summaries. |
| [`flyteplugins.union.remote.Member`](flyteplugins.union.remote/member) | Represents a Union organization member (user or application). |
| [`flyteplugins.union.remote.MetricResult`](flyteplugins.union.remote/metricresult) | The result of querying one metric. |
| [`flyteplugins.union.remote.MetricSeries`](flyteplugins.union.remote/metricseries) | One time series of a metric result, e.g. one container or one GPU device. |
| [`flyteplugins.union.remote.Metrics`](flyteplugins.union.remote/metrics) | Pod metrics of a task's action attempt or of an app, as shown in the Union UI. |
| [`flyteplugins.union.remote.NodeGroup`](flyteplugins.union.remote/nodegroup) | One declared node group of a cluster: a pool of nodes and the shape each node has. |
| [`flyteplugins.union.remote.NodeGroups`](flyteplugins.union.remote/nodegroups) | A cluster's declared node groups, as stored, with the generation they were read at. |
| [`flyteplugins.union.remote.Org`](flyteplugins.union.remote/org) | A Union organization, with the limits and entitlements it runs with. |
| [`flyteplugins.union.remote.OrgLimitRow`](flyteplugins.union.remote/orglimitrow) | One limit or entitlement of an org: what it runs with, the tier default, and why they differ. |
| [`flyteplugins.union.remote.Policy`](flyteplugins.union.remote/policy) | Represents a Union RBAC Policy. |
| [`flyteplugins.union.remote.Queue`](flyteplugins.union.remote/queue) | Represents a Union scheduling queue. |
| [`flyteplugins.union.remote.Role`](flyteplugins.union.remote/role) | Represents a Union RBAC Role. |
| [`flyteplugins.union.remote.SSHDebug`](flyteplugins.union.remote/sshdebug) | Resolved SSH-into-task connect info for a running debug action. |
| [`flyteplugins.union.remote.Sandbox`](flyteplugins.union.remote/sandbox) | Remote record for a standalone sandbox on Union. |
| [`flyteplugins.union.remote.SandboxBaseDisk`](flyteplugins.union.remote/sandboxbasedisk) | Base disk recorded when a sandbox was created. |
| [`flyteplugins.union.remote.SandboxPool`](flyteplugins.union.remote/sandboxpool) | The nodes of one runtime that run the organization's sandboxes in one cluster pool. |
| [`flyteplugins.union.remote.SandboxPoolExistsError`](flyteplugins.union.remote/sandboxpoolexistserror) | ``SandboxPool.create``: the cluster pool already has a sandbox pool of that runtime. |
| [`flyteplugins.union.remote.SandboxPoolNotFoundError`](flyteplugins.union.remote/sandboxpoolnotfounderror) | ``SandboxPool.get``, ``update`` or ``delete``: the cluster pool has no sandbox pool of that runtime. |
| [`flyteplugins.union.remote.SandboxRun`](flyteplugins.union.remote/sandboxrun) | One run of a sandbox: its first, or one a resume started. |
| [`flyteplugins.union.remote.SandboxTemplateMissingError`](flyteplugins.union.remote/sandboxtemplatemissingerror) | The template run returned a cached template whose artifact no longer exists: make it with ``force``. |
| [`flyteplugins.union.remote.SystemLogs`](flyteplugins.union.remote/systemlogs) | Logs of the Union system components running on a cluster's dataplane. |
| [`flyteplugins.union.remote.User`](flyteplugins.union.remote/user) | Represents a Union user. |
| [`flyteplugins.union.remote.VolumeExplore`](flyteplugins.union.remote/volumeexplore) | A resolved `Volume` plus the IO to inspect and walk its lineage. |
| [`flyteplugins.union.remote.VolumeResolveError`](flyteplugins.union.remote/volumeresolveerror) | No (or ambiguous) Volume-typed value could be resolved on an action. |
| [`flyteplugins.union.sandbox.CommandResult`](flyteplugins.union.sandbox/commandresult) | Result of a finished command from `Sandbox.run` or `Process.wait`. |
| [`flyteplugins.union.sandbox.ConnectPhase`](flyteplugins.union.sandbox/connectphase) | Progress event passed to the ``on_phase`` callback of `SandboxEnvironment.connect`. |
| [`flyteplugins.union.sandbox.FileEntry`](flyteplugins.union.sandbox/fileentry) | Metadata for a single entry returned by `FileSystem.ls` or `FileSystem.stat`. |
| [`flyteplugins.union.sandbox.FileSystem`](flyteplugins.union.sandbox/filesystem) | File operations inside a sandbox (``sb.fs``). |
| [`flyteplugins.union.sandbox.Mount`](flyteplugins.union.sandbox/mount) | A block volume mounted in a sandbox: ``mounts={"/data": Mount(vol, mode="rw")}``. |
| [`flyteplugins.union.sandbox.MountedVolume`](flyteplugins.union.sandbox/mountedvolume) | A block volume mounted in a running sandbox (``sb.mounts[path]``). |
| [`flyteplugins.union.sandbox.Network`](flyteplugins.union.sandbox/network) | Outbound network policy for a sandbox. |
| [`flyteplugins.union.sandbox.Process`](flyteplugins.union.sandbox/process) | A running command returned by `Sandbox.start` or `Sandbox.process`. |
| [`flyteplugins.union.sandbox.Sandbox`](flyteplugins.union.sandbox/sandbox) | A running sandbox, opened via ``env.session(name)`` or ``env.connect(name)``. |
| [`flyteplugins.union.sandbox.SandboxCommandFailed`](flyteplugins.union.sandbox/sandboxcommandfailed) | A command exited with a nonzero status when ``check=True`` (the default). |
| [`flyteplugins.union.sandbox.SandboxCommandTimedOut`](flyteplugins.union.sandbox/sandboxcommandtimedout) | A command exceeded its ``timeout`` and was stopped. |
| [`flyteplugins.union.sandbox.SandboxEnvironment`](flyteplugins.union.sandbox/sandboxenvironment) | Configuration for sandboxes opened with `session` or `connect`. |
| [`flyteplugins.union.sandbox.SandboxNotFound`](flyteplugins.union.sandbox/sandboxnotfound) | No sandbox with that name exists (raised by ``env.connect(..., create=False)``). |
| [`flyteplugins.union.sandbox.SandboxProcessError`](flyteplugins.union.sandbox/sandboxprocesserror) | A command's stream broke or ended abnormally, or the sandbox has no command with that ``id``. |
| [`flyteplugins.union.sandbox.SandboxSessionEnded`](flyteplugins.union.sandbox/sandboxsessionended) | A call failed because the sandbox ended (for example, it was lost, ran past ``max_duration``, or was aborted). |
| [`flyteplugins.union.sandbox.SandboxSessionError`](flyteplugins.union.sandbox/sandboxsessionerror) | A sandbox could not be started, reached, or resumed. |
| [`flyteplugins.union.sandbox.SandboxSnapshot`](flyteplugins.union.sandbox/sandboxsnapshot) | A sandbox's disk, memory, running processes, and mounts captured with ``sb.snapshot()`` or ``sb.suspend()``. |
| [`flyteplugins.union.sandbox.SandboxUsageError`](flyteplugins.union.sandbox/sandboxusageerror) | Invalid argument or disallowed operation on a sandbox (for example, bad options or calling a closed sandbox). |
| [`flyteplugins.union.sandbox.SandboxVolume`](flyteplugins.union.sandbox/sandboxvolume) | An immutable sandbox disk committed with ``sb.commit()`` or ``sb.close(commit=True)``. |
| [`flyteplugins.union.sandbox.SessionStartup`](flyteplugins.union.sandbox/sessionstartup) | Timing breakdown for starting and connecting to a sandbox, in seconds (``sb.startup``). |
| [`flyteplugins.union.sandbox.SnapshotFuture`](flyteplugins.union.sandbox/snapshotfuture) | Handle for an in-progress snapshot from ``sb.snapshot(wait=False)`` or ``sb.suspend(wait=False)``. |
| [`flyteplugins.union.sandbox.Tty`](flyteplugins.union.sandbox/tty) | Terminal configuration for `Sandbox.start` (``tty=Tty(rows, cols)``). |

### Functions

| Function | Description |
|-|-|
| [`flyteplugins.union.debug()`](flyteplugins.union/_index#debug) | Launch a task, or relaunch an existing run, with ssh-into-task debug enabled. |
| [`flyteplugins.union.fork()`](flyteplugins.union/_index#fork) | Fork run *run_name*, replaying it with new code and/or inputs. |
| [`flyteplugins.union.fork_plan()`](flyteplugins.union/_index#fork_plan) | Roughly what `fork(run_name, ...)` with these arguments would reuse, without forking. |
| [`flyteplugins.union.with_debugcontext()`](flyteplugins.union/_index#with_debugcontext) | Like `flyte.with_runcontext`, but preconfigured for ssh-into-task debug. |
| [`flyteplugins.union.with_forkcontext()`](flyteplugins.union/_index#with_forkcontext) | Like `flyte.with_runcontext`, but the returned runner can also `fork(run_name, ...)`. |
| [`flyteplugins.union.factory.build()`](flyteplugins.union.factory/_index#build) | Name the artifact (or artifacts) one task call makes. |
| [`flyteplugins.union.factory.materialize()`](flyteplugins.union.factory/_index#materialize) | Start a run of ``<factory>.materialize`` and return the ``flyte.remote.Run``. |
| [`flyteplugins.union.factory.on()`](flyteplugins.union.factory/_index#on) | Materialize when a source gets a new version, or on a schedule. |
| [`flyteplugins.union.factory.partition()`](flyteplugins.union.factory/_index#partition) | Pass the instance's value of ``dim`` to a task parameter. |
| [`flyteplugins.union.factory.serve()`](flyteplugins.union.factory/_index#serve) | Name the app a factory ends in. |
| [`flyteplugins.union.factory.source()`](flyteplugins.union.factory/_index#source) | An artifact made outside this factory. |
| [`flyteplugins.union.io.allow_volumes()`](flyteplugins.union.io/_index#allow_volumes) | Enable `Volume` mounts in a task pod with **zero privileges**. |
| [`flyteplugins.union.io.with_local_flyteplugins()`](flyteplugins.union.io/_index#with_local_flyteplugins) | Package the **locally checked-out** flyteplugins-union (built to a wheel) and an optional local ``juicefs`` binary into ``base`` — for iterating on an *unreleased* plugin build against a real cluster. |
| [`flyteplugins.union.remote.create_sandbox_template()`](flyteplugins.union.remote/_index#create_sandbox_template) | Make the template a sandbox pool in ``cluster_pool`` copies session disks from, and publish it. |
| [`flyteplugins.union.utils.with_local_flyteplugins_union()`](flyteplugins.union.utils/_index#with_local_flyteplugins_union) | Layer the locally-built ``flyteplugins-union`` wheel onto ``img``. |

### Packages

| Package | Description |
|-|-|
| [`flyteplugins.union`](flyteplugins.union/_index) | Union SDK - Proprietary extensions for Flyte. |
| [`flyteplugins.union.factory`](flyteplugins.union.factory/_index) | Factories: a declared graph of partitioned artifacts the platform can materialize on demand. |
| [`flyteplugins.union.io`](flyteplugins.union.io/_index) | Persistent, mountable `Volume` type for the Flyte SDK v2. |
| [`flyteplugins.union.remote`](flyteplugins.union.remote/_index) | Union remote control plane objects. |
| [`flyteplugins.union.sandbox`](flyteplugins.union.sandbox/_index) | Sandboxes for running untrusted or interactive code on Union. |
| [`flyteplugins.union.utils`](flyteplugins.union.utils/_index) | Public utilities for ``flyteplugins.union``. |


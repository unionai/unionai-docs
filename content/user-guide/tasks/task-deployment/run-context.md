---
title: Run context
description: Set where a run executes, where its outputs go, and how caching behaves.
icon: sliders
weight: 10
variants: +flyte +union
---

# Run context

Every Flyte run has a **run context**: a set of invocation-time parameters that control where the run executes, where its outputs are stored, how caching behaves, and more.

There are two sides to run context:

- **Write side**: `flyte.with_runcontext()` sets run parameters before the run starts (programmatic) or via CLI flags.
- **Read side**: `flyte.ctx()` accesses run parameters inside a running task.

## Configuring a run with `flyte.with_runcontext()`

`flyte.with_runcontext()` returns a runner object. Call `.run(task, ...)` on it to start the run with the specified context:

{{< code file="/unionai-examples/v2/user-guide/task-deployment/run-context/run_context.py" fragment="basic" lang="python" >}}

All parameters are optional. Unset parameters inherit from the configuration file (`config.yaml`) or system defaults.

### Execution target

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | `"local"` \| `"remote"` | *from config* | Where the run executes. `"remote"` runs on the Flyte backend your config points at, whether a devbox or a deployed cluster; `"local"` runs in-process. |
| `project` | `str` | *from config* | Project to run in. |
| `domain` | `str` | *from config* | Domain to run in (e.g. `"development"`, `"production"`). |
| `name` | `str` | *auto-generated* | Custom name for the run, visible in the UI. |
| `version` | `str` | *from code bundle* | Version string for the ephemeral task deployment. |
| `queue` | `str` | *per-task setting* | Cluster queue to schedule the run on. Overrides the task's `queue`. |
| `interruptible` | `bool` | *per-task setting* | Override the interruptible setting for all tasks in the run. `True` allows spot/preemptible instances; `False` forces non-interruptible instances. |

{{< variant union >}}
{{< markdown >}}
> [!NOTE]
> `with_runcontext()` also accepts a `debug` parameter (`bool`, default `False`): launch the run in debug mode, starting a browser-based VS Code session on the task pod so you can step through the task interactively. See [Debug a run](./debug-runs).
{{< /markdown >}}
{{< /variant >}}

### Storage

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `raw_data_path` | `str` | *from config* | Storage prefix for offloaded data types ([Files](../task-programming/files-and-directories), [Dirs](../task-programming/files-and-directories), [DataFrames](../task-programming/dataframes), checkpoints). Accepts local paths and any remote scheme the storage layer resolves: `s3://`, `gs://`, `abfs://` and `abfss://` natively, plus any other scheme `fsspec` has a filesystem for (such as `hf://`). |
| `run_base_dir` | `str` | *auto-generated* | Base directory for the run's inputs, outputs, and intermediate per-action artifacts in the data plane object store. Distinct from `raw_data_path`. |

{{< variant flyte >}}
{{< markdown >}}
On the open-source Flyte backend, remote runs apply `raw_data_path` (or `--raw-data-path`) only with flyteorg/flyte `v2.0.54` or later.
{{< /markdown >}}
{{< /variant >}}

For the difference between what `raw_data_path` controls (offloaded values) and what stays at the deployment-configured location (`inputs.pb`, `outputs.pb`, Decks) or in the control plane database, see [Where your data lives](../../get-started/core-concepts/where-data-lives).

To direct all task outputs to a specific bucket for a run:

{{< code file="/unionai-examples/v2/user-guide/task-deployment/run-context/run_context.py" fragment="raw-data-path" lang="python" >}}

The equivalent CLI flag is `--raw-data-path`. See [Run command options](./run-command-options#--raw-data-path) for CLI usage.

### Caching

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `overwrite_cache` | `bool` | `False` | Re-execute all tasks even if a cached result exists, and overwrite the cache with new results. |
| `disable_run_cache` | `bool` | `False` | In local runs, skip task cache lookups and writes entirely. As of flyte 2.12, remote runs don't send this setting to the backend, so cached task results are still used. |
| `cache_lookup_scope` | `"global"` \| ... | `"global"` | Scope for cache lookups. |

### Identity and resources

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `service_account` | `str` | *from config* | Kubernetes service account for task pods. |
| `env_vars` | `Dict[str, str]` | `None` | Additional environment variables to inject into task containers. |
| `labels` | `Dict[str, str]` | `None` | User-defined `key=value` labels attached to the run — used to filter/organize runs (`flyte get run --with-label`) and propagated to the task pods as Kubernetes labels. |
| `annotations` | `Dict[str, str]` | `None` | User-defined `key=value` annotations attached to the run and propagated to the task pods as Kubernetes annotations (not filterable; no CLI flag). |

Labels tag a run with arbitrary `key=value` metadata so you can find and group related runs later, and are also propagated to the run's task pods as Kubernetes labels (available for cluster-level monitoring, routing, or policies). Set them programmatically with `with_runcontext(labels={...})`, or from the CLI with the repeatable `--label` flag:

```bash
flyte run --label team=ml --label env=prod my_example.py main
```

To list and filter runs by their labels, see [Filtering runs by label](./interacting-with-runs#filtering-runs-by-label).

### Logging

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `log_level` | `int` | *from config* | Python log level for the framework logger (`flyte`), e.g. `logging.DEBUG`. |
| `user_log_level` | `int` | *from config* | Python log level for the user logger (`flyte.user`, i.e. `flyte.logger`). |
| `log_format` | `"console"` \| `"json"` | `"console"` | Log output format. |
| `reset_root_logger` | `bool` | `False` | If `True`, clear the root logger's existing handlers and install Flyte's own; with `flyte` 2.12.5 or later, Python warnings are also routed through Flyte's root handler. If `False` (the default), leave existing root handlers in place and wrap their formatters with the run/action context, unless `wrap_root_handlers` is `False`. |
| `wrap_root_handlers` | `bool` | `True` | If `False`, Flyte doesn't wrap the formatters of existing root handlers, so it leaves them unchanged. Sets `FLYTE_WRAP_ROOT_HANDLERS=0` in the task container. Ignored when `reset_root_logger` is `True`. Requires `flyte` 2.16.0 or later. |

For setting the logging level (including via environment variables), the framework-vs-user logger split, and capturing third-party library logs as JSON with `reset_root_logger`, see [Logging](../task-configuration/logging).

### Code bundling

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `copy_style` | `"loaded_modules"` \| `"all"` \| `"none"` | `"loaded_modules"` | Code bundling strategy. See [Run command options](./run-command-options#--copy-style). |
| `dry_run` | `bool` | `False` | Build and upload the code bundle without executing the run. |
| `copy_bundle_to` | `Path` | `None` | When `dry_run=True`, copy the bundle to this local path. |
| `interactive_mode` | `bool` | *auto-detected* | Override interactive mode detection (set automatically for Jupyter notebooks). |
| `preserve_original_types` | `bool` | `False` | Keep native DataFrame types (e.g. `pd.DataFrame`) rather than converting to `flyte.io.DataFrame` when deserializing outputs. |

### Context propagation

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `custom_context` | `Dict[str, str]` | `None` | Metadata propagated through the entire task hierarchy. Readable inside any task via `flyte.ctx().custom_context`. See [Custom context](../task-programming/custom-context). |

---

## Reading context inside a task with `flyte.ctx()`

Inside a running task, `flyte.ctx()` returns a `TaskContext` object with information about the current execution. Outside of a task, it returns a null context that is falsy and whose fields are all `None`. It is never `None` itself, so check it with `if flyte.ctx():` rather than `is None`.

{{< code file="/unionai-examples/v2/user-guide/task-deployment/run-context/run_context.py" fragment="read-ctx" lang="python" >}}

### `TaskContext` fields

| Field | Type | Description |
|-------|------|-------------|
| `action` | `ActionID` | Identity of this specific action (task invocation) within the run. |
| `mode` | `"local"` \| `"remote"` | Execution mode of the current run. |
| `version` | `str` | Version of the deployed task code bundle. |
| `raw_data_path` | `RawDataPath` | Storage prefix where offloaded outputs are written, as a string in its `.path` attribute. |
| `run_base_dir` | `str` | Base directory for the run's inputs, outputs, and intermediate per-action artifacts in the data plane object store. |
| `custom_context` | `Dict[str, str]` | Propagated context metadata from `with_runcontext()`. |
| `disable_run_cache` | `bool` | Whether `disable_run_cache` was set for this run. Set only in local runs; as of flyte 2.12, in remote runs it is `False`. |
| `is_in_cluster()` | method | Returns `True` when `mode == "remote"`. Useful for branching local/remote behavior. |

### `ActionID` fields

The `ctx.action` object identifies this specific task invocation:

| Field | Type | Description |
|-------|------|-------------|
| `name` | `str` | Unique identifier for this action. |
| `run_name` | `str` | Name of the parent run (defaults to `name` if not set). |
| `project` | `str \| None` | Project the action runs in. |
| `domain` | `str \| None` | Domain the action runs in. |
| `org` | `str \| None` | Organization. |

### Naming external resources

`ctx.action.run_name` is useful for tying external tool runs (experiment trackers, dashboards) to the corresponding Flyte run:

{{< code file="/unionai-examples/v2/user-guide/task-deployment/run-context/run_context.py" fragment="integration-naming" lang="python" >}}

This ensures that when you look up a run in Weights & Biases (or any other tool), its name matches what you see in the Flyte UI.

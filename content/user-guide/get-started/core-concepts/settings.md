---
title: Settings
description: Set defaults at each level of the org, domain, and project hierarchy.
icon: sliders
weight: 7
variants: +flyte +union
---

# Settings

{{< key product_name >}} provides a hierarchical settings system for configuring default behavior at each level of your [org → domain → project hierarchy](./projects-and-domains). Settings defined at a broader scope are inherited by narrower scopes, and any scope can override an inherited value.

Most settings are **defaults only**: they apply when a task or workflow does not specify a value directly. Per-task configuration (such as `Resources` or `TaskEnvironment`) takes precedence over scope-level settings. The exception is `task_resource.max.*` settings, which are enforced as hard limits that cannot be exceeded by per-task configuration.

## Scope hierarchy

Settings are stored at three scope levels:

{{< variant union >}}
{{< markdown >}}

| Scope | Who manages it | Inherits from |
|-------|---------------|---------------|
| **Org** | Org admins | - |
| **Domain** | Org admins | Org |
| **Project** | Org admins, and users with `administer_project` on the project | Domain, then org |

When a setting has no value at the current scope, the next broader scope is consulted automatically.

You can edit settings in the console, with the `flyte` CLI, or from Python. All three change the same values.

{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}

| Scope | Applies to | Inherits from |
|-------|-----------|---------------|
| **Org** | Every domain and project in the Flyte deployment | - |
| **Domain** | Every project in that domain | Org |
| **Project** | One project in one domain | Domain, then org |

Flyte has no organizations, so the org scope is a single deployment-wide record. Any org name a client sends is ignored when the record is stored.

When a setting has no value at the current scope, the next broader scope is consulted automatically.

You can edit settings with the `flyte` CLI or from Python. Both change the same values.

{{< /markdown >}}
{{< /variant >}}
{{< variant union >}}
{{< markdown >}}

## Edit settings in the console

Open **Settings → Default Settings**. The page has one tab per scope:

- **Organization**: the org's settings.
- **Domain**: pick a domain to edit its settings.
- **Project**: pick a project and one of its domains to edit the settings for that project-domain pair.

To change a value, you need the action the [Permissions](#permissions) table lists for that scope: `administer_account` on the **Organization** and **Domain** tabs, `administer_project` on the **Project** tab.

{{< /markdown >}}
{{< /variant >}}

## Edit settings with the CLI

Use `flyte edit settings` to view and modify settings interactively. The command opens your `$EDITOR` with a structured YAML file showing the current state of that scope.

```shell
# Edit org-level settings
flyte edit settings

# Edit domain-level settings (inherits from org)
flyte edit settings --domain production

# Edit project-level settings (inherits from domain, then org)
flyte edit settings --domain production --project ml-pipeline
```

The editor file has three sections:

- **Local overrides**: values explicitly set at this scope.
- **Inherited settings**: values resolved from a parent scope, shown as comments with their origin.
- **Available settings**: all remaining keys, shown as commented placeholders with descriptions.

Example editor file for a domain that has one local override and one inherited setting:

```yaml
### Settings for scope: DOMAIN(production)
## Remove or comment out a line to inherit that setting from the parent scope.
## Set a value to ~unset to explicitly clear it, blocking parent inheritance.

### Local overrides
## Default queue for task runs
run.default_queue: fast-queue

### Inherited settings (uncomment to override at this scope)
## Kubernetes service account for task pods
# security.service_account: default  ## inherited from ORG

### Available settings (uncomment and edit to set at this scope)
## Base path for raw data storage (e.g. s3://my-bucket/prefix)
# storage.raw_data_path: ''
## CPU resource quantity (e.g. "500m", "2")
# task_resource.min.cpu: ''
## Memory resource quantity (e.g. "256Mi", "4Gi")
# task_resource.min.memory: ''
...
```

The three comment prefixes have distinct roles:

| Prefix | Meaning |
|--------|---------|
| `###` | Section header |
| `##` | Field description or metadata |
| `#` | Inactive setting: remove the leading `#` to activate |

To set or change a value, uncomment the relevant line and edit it. To stop overriding a setting and revert to inheriting from the parent scope, comment out or delete the line entirely.

When you save and close the editor, the CLI prints a summary of your changes and asks for confirmation before applying them:

```
Changes to apply:
Added overrides:
  + run.default_queue: fast-queue
Modified overrides:
  ~ task_resource.min.cpu: 500m → 2

Apply these changes? [Y/n]:
```

> [!NOTE]
> If your YAML fails to parse after saving, the editor reopens with an error header above your content so you can correct the syntax without losing your work. If you decline to reopen, your edits are saved automatically to `~/.flyte/settings-edit-<timestamp>.yaml`.

### Apply settings from a file

For CI pipelines or scripted setup, use `--from-file` to skip the interactive editor entirely:

```shell
flyte edit settings --domain production --from-file settings.yaml
```

The file should be a plain YAML mapping of dot-notation keys to values. Changes are printed and applied immediately without a confirmation prompt.

The file replaces every override at that scope. Any key it leaves out reverts to inheriting from the parent scope. To keep the existing overrides, write the scope to a file with `flyte get settings --domain production -o settings.yaml`, edit that file, and apply it.

## Edit settings from Python

The same scopes can be read and written from Python with `flyte.remote.Settings`: useful for scripted setup, audits, or wiring configuration into your own tooling. Fetch a scope with `get_settings_for_edit()`, inspect its values, then write them back with `update_settings()`.

```python
import flyte.remote as remote

# Fetch a scope. With no arguments you get the org scope; pass `domain`,
# or `domain` and `project`, to narrow it.
settings = remote.Settings.get_settings_for_edit(domain="production", project="ml-pipeline")

# Effective settings: every key resolved through inheritance, each tagged
# with the scope it came from (ORG, DOMAIN, or PROJECT).
for s in settings.effective_settings:
    print(s.key, "=", s.value, "from", s.origin)

# Local settings: only the keys explicitly overridden at *this* scope.
for s in settings.local_settings:
    print(s.key, "=", s.value)

# Every settable key, in dot notation:
print(remote.Settings.available_keys())
```

If you want plain dictionaries instead of the origin-annotated objects, `settings.effective_values()` and `settings.local_overrides()` each return a `{key: value}` mapping.

To change settings, pass a mapping of dot-notation keys to `update_settings()`:

```python
settings.update_settings({
    "run.default_queue": "fast-queue",
    "task_resource.min.cpu": "2",
})
```

`update_settings()` **replaces the complete set of local overrides** for the scope the object was fetched for: keys you include are set locally, and any key you omit reverts to inheriting from the parent scope. The call uses optimistic locking against the version returned by `get_settings_for_edit()`. If another writer changed the same scope in between, re-fetch the scope and re-apply. To explicitly clear a value so it blocks parent inheritance (rather than reverting to it), use the `~unset` token in the `flyte edit settings` editor described above.

> [!NOTE]
> Treat `available_keys()` as the source of truth for which keys are settable on your version. The set grows over time, so prefer it over hardcoding key names.

## Available settings

{{< variant union >}}
{{< markdown >}}

| Key | Type | Description |
|-----|------|-------------|
| `run.default_queue` | string | Default queue for task runs |
| `security.service_account` | string | Kubernetes service account for task pods |
| `storage.raw_data_path` | string | Base path for raw data storage (e.g. `s3://my-bucket/prefix`) |
| `task_resource.min.cpu` | quantity | Minimum CPU request applied to task pods (e.g. `500m`, `2`) |
| `task_resource.min.gpu` | quantity | Minimum GPU request applied to task pods (e.g. `1`) |
| `task_resource.min.memory` | quantity | Minimum memory request applied to task pods (e.g. `256Mi`, `4Gi`) |
| `task_resource.min.storage` | quantity | Minimum ephemeral storage request applied to task pods (e.g. `10Gi`) |
| `task_resource.max.cpu` | quantity | Maximum CPU limit enforced on task pods: cannot be overridden by per-task configuration |
| `task_resource.max.gpu` | quantity | Maximum GPU limit enforced on task pods: cannot be overridden by per-task configuration |
| `task_resource.max.memory` | quantity | Maximum memory limit enforced on task pods: cannot be overridden by per-task configuration |
| `task_resource.max.storage` | quantity | Maximum ephemeral storage limit enforced on task pods: cannot be overridden by per-task configuration |
| `task_resource.mirror_limits_request` | bool | When `true`, resource limits are set equal to requests |
| `labels` | map | Kubernetes labels applied to task pods |
| `annotations` | map | Kubernetes annotations applied to task pods |
| `environment_variables` | map | Environment variables injected into task pods |

{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}

Flyte v2.0.56 or later applies these settings when it creates a run. The `task_resource.*` keys need v2.0.58 or later.

| Key | Type | Description |
|-----|------|-------------|
| `run.default_queue` | string | Default queue for task runs |
| `run.max_action_concurrency` | integer | Maximum number of actions of a run that execute at once. `0` means unlimited |
| `run.run_base_dir` | string | Base directory for run metadata such as inputs and outputs (for example, `s3://my-bucket/prefix`) |
| `storage.raw_data_path` | string | Base path for raw data storage (for example, `s3://my-bucket/prefix`) |
| `security.service_account` | string | Kubernetes service account for task pods |
| `pod_template_name` | string | Name of the Kubernetes PodTemplate used as the base for task pods |
| `task_resource.min.cpu` | quantity | Default CPU request for task pods (for example, `500m`, `2`) |
| `task_resource.min.gpu` | quantity | Has no effect: a task that requests GPUs uses its own count |
| `task_resource.min.memory` | quantity | Default memory request for task pods (for example, `256Mi`, `4Gi`) |
| `task_resource.min.storage` | quantity | Default ephemeral storage request and limit for task pods (for example, `10Gi`) |
| `task_resource.max.cpu` | quantity | Maximum CPU request and limit for task pods |
| `task_resource.max.gpu` | quantity | Maximum GPU request and limit for task pods |
| `task_resource.max.memory` | quantity | Maximum memory request and limit for task pods |
| `task_resource.max.storage` | quantity | Maximum ephemeral storage request and limit for task pods |
| `task_resource.default_accelerator` | accelerator | Accelerator for a task that requests GPUs but names none (for example, `nvidia-l4`) |
| `labels` | map | Kubernetes labels applied to task pods |
| `annotations` | map | Kubernetes annotations applied to task pods |
| `environment_variables` | map | Environment variables injected into task pods |

A value in the run request always wins: a setting only fills a field the request leaves empty. For the map settings, a setting adds only the keys the request does not set.

The settings service also stores keys that Flyte does not apply to runs, such as `task_resource.mirror_limits_request`, `security.kubernetes_namespace`, and the `app.*` and `observability.*` keys. `available_keys()` lists them, but setting them has no effect on a Flyte deployment.

{{< /markdown >}}
{{< /variant >}}

Quantity values use Kubernetes resource quantity format. Examples: `500m` (0.5 CPU), `2` (2 CPU), `256Mi` (256 mebibytes), `4Gi` (4 gibibytes).

{{< variant flyte >}}
{{< markdown >}}

## Set default task resources

Use the `task_resource.*` settings to give every task in a scope default resources and an upper bound. This example sets them for the `flytesnacks` project in the `development` domain.

Write the values to a file, `resources.yaml`:

```yaml
task_resource.min.cpu: "500m"
task_resource.min.memory: "512Mi"
task_resource.min.storage: "1Gi"
task_resource.max.cpu: "2"
task_resource.max.memory: "2Gi"
task_resource.default_accelerator: nvidia-l4
```

Apply the file, then check the result. The file replaces the project's existing overrides, so if it has any, add them to the file first (see [Apply settings from a file](#apply-settings-from-a-file)).

```bash
flyte edit settings --domain development --project flytesnacks --from-file resources.yaml
flyte get settings --domain development --project flytesnacks
```

The settings take effect for runs created after the change. Child actions use the same defaults as the run they belong to.

For each resource, the task pod gets its values in this order:

1. **Request**: the task's own request. If the task sets only a limit, the request equals the limit. If the task sets neither, the request is `task_resource.min.*`. Without that setting, CPU and memory fall back to the executor's configured defaults.
2. **Limit**: the task's own limit. If the task sets none, the limit equals the request.
3. **Cap**: if the request or the limit is above `task_resource.max.*`, it is lowered to the maximum.

With the settings above:

| Task resources | Pod request and limit |
|----------------|-----------------------|
| None | `cpu: 500m`, `memory: 512Mi` |
| `Resources(cpu="250m", memory="256Mi")` | `cpu: 250m`, `memory: 256Mi` |
| `Resources(cpu=1, memory="1Gi")` | `cpu: 1`, `memory: 1Gi` |
| `Resources(cpu=4, memory="8Gi")` | `cpu: 2`, `memory: 2Gi` |

`task_resource.min.*` is a default, not a floor: a task that asks for less than the minimum gets what it asks for.

Every row also gets `ephemeral-storage: 1Gi` as both request and limit from `task_resource.min.storage`. Kubernetes evicts a pod that writes more than its ephemeral-storage limit to local disk, so set this no lower than your tasks' scratch space.

GPUs follow the same order, but only for a task that requests GPUs, and that task's own count always applies. So `task_resource.min.gpu` has no effect: it never adds a GPU to a task that asks for none.

A task asking for more than the maximum still runs, with the maximum. It does not fail validation.

If `task_resource.min.*` is above `task_resource.max.*` for the same resource, Flyte uses the maximum as the default.

`task_resource.default_accelerator` applies only to a task that requests GPUs and does not set an accelerator. A task that names its own accelerator, for example with `Resources(gpu="A100:1")`, keeps it. The value is one accelerator name, such as `nvidia-l4` or `nvidia-a100`.

Default task resources require Flyte v2.0.58 or later. Setting `task_resource.default_accelerator` from the CLI requires `flyte` 2.10.1 or later.

{{< /markdown >}}
{{< /variant >}}

## Inheritance rules

**Scalar settings** (`run`, `security`, `storage`, and `task_resource` fields): the most specific scope with a value wins. If the project sets `run.default_queue`, that value is used. If not, the domain's value is checked, then the org's.

**Map settings** (`labels`, `annotations`, and `environment_variables`): entries merge across scopes, with parent entries applied first and child entries overriding on key conflict. For example, if the org sets `LOG_LEVEL=info` and the project sets `LOG_LEVEL=debug`, the project's value wins.

### Explicitly clearing a value

Set a value to `~unset` to stop inheritance at that scope without providing a value of its own. Child scopes can still define their own value. For map settings, `~unset` clears all accumulated entries from parent scopes.

```yaml
# This domain has no service account — child projects are free to set their own.
security.service_account: ~unset

# Clear all environment variables inherited from org at this domain level.
environment_variables: ~unset
```

## Relationship to task configuration

Most settings provide defaults only. Any value set directly on a task (through `Resources`, `TaskEnvironment`, task decorator arguments, or a per-invocation override) takes precedence over the scope-level setting for that task, regardless of which scope the setting was defined at.

For example, if the org sets `task_resource.min.cpu: "500m"` as a default, a task with `@task(resources=Resources(cpu="2"))` will still use `2` CPUs.

`task_resource.max.*` settings are the exception: they are enforced as hard limits and cannot be overridden by per-task configuration. If a task specifies a resource value above the configured maximum, the maximum takes precedence.

{{< variant union >}}
{{< markdown >}}

## Permissions

Settings operations require the following actions, scoped to the org, domain, or project being accessed:

| Operation | Required action |
|-----------|----------------|
| View settings | `view_flyte_inventory` |
| Create or update org or domain settings | `administer_account` |
| Create or update project settings | `administer_project` |

The **Admin** built-in role includes all of these actions. The **Contributor** and **Viewer** roles include `view_flyte_inventory` but neither administer action, so they can view settings but can't change them. See [User management](../../user-management) for details on roles and how to assign them.

## Console pages and CLI commands

Most pages under **Settings** in the console have `flyte` CLI equivalents. Commands from the `flyteplugins-union` package need that package installed alongside `flyte`: see [Install the SDK](../quickstart#install-the-sdk).

| Console page | CLI commands | Package |
|--------------|--------------|---------|
| **Default Settings** | `flyte get settings`, `flyte edit settings` | `flyte` |
| **Secrets** | `flyte create secret`, `flyte get secret`, `flyte delete secret` | `flyte` |
| **User Management** (**Users**, **Policies**, and **Roles** tabs) | `user`, `member`, `role`, `policy`, and `assignment` commands | `flyteplugins-union` |
| **User Management** (**OAuth Apps** tab) | `flyte create api-key`, `flyte get api-key`, `flyte delete api-key` | `flyteplugins-union` |
| **Clusters** (shown to users who can view clusters) | `cluster` and `cluster-pool` commands | `flyteplugins-union` |
| **Queues** (shown to users who can view queues) | `queue` commands | `flyteplugins-union` |
| **Inference Gateway** | None: console only | - |

The [Flyte CLI reference](../../../api-reference/flyte-cli) lists every command and its options.

{{< /markdown >}}
{{< /variant >}}

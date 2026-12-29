---
title: Projects and domains
description: How organizations, projects, and domains partition your work and its resources.
icon: folder2-open
weight: 6
variants: +flyte +union
---

# Projects and domains

{{< key product_name >}} organizes work into a hierarchy of **organization**, **projects**, and **domains**.

- **Organization**: Your {{< key product_name >}} instance, typically representing a company or department. Set up during onboarding and mapped to your endpoint URL (e.g., `my-org.my-company.com`). You do not create or manage organizations directly. The organization is normally determined automatically from your endpoint URL, but you can override it with the `--org` flag on any CLI command (e.g., `flyte --org my-org get project`). This is only relevant if you have a multi-organization installation.
- **Project**: A logical grouping of related tasks, apps, triggers, and runs. Projects are the primary unit you create and manage.
- **Domain**: An environment classification within each project. Three fixed domains exist: `development`, `staging`, and `production`. Domains cannot be created or deleted.

Every project contains all three domains, creating **project-domain pairs** like `my-project/development`, `my-project/staging`, and `my-project/production`. Tasks, apps, triggers, runs, and data are scoped to a specific project-domain pair.

## How projects and domains are used

When you run or deploy workflows, you target a project and domain:

{{< variant flyte >}}
{{< markdown >}}

- **CLI**: Use `--project` and `--domain` flags with `flyte run` or `flyte deploy`, or set defaults in your [configuration file](../run-modes/running-devbox#configure).
{{< /markdown >}}
{{< /variant >}}
{{< variant union >}}
{{< markdown >}}
- **CLI**: Use `--project` and `--domain` flags with `flyte run` or `flyte deploy`, or set defaults in your [configuration file](../run-modes/running-remote).
{{< /markdown >}}
{{< /variant >}}
- **Python SDK**: Specify `project` and `domain` in `flyte.init` or `flyte.init_from_config`.

{{< variant union >}}
{{< markdown >}}
Projects and domains also determine:

- **Access control**: RBAC policies scope permissions to an organization, project, domain, or project-domain pair. See [User management](../../user-management).
- **Data isolation**: Storage and cache are isolated per project-domain pair.
- **Settings**: Default behavior (such as the task queue, resource requests, and environment variables) can be configured at org, domain, or project scope. See [Settings](./settings).
{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}
Projects and domains also determine data isolation. Storage and cache are isolated per project-domain pair.
{{< /markdown >}}
{{< /variant >}}

## Managing projects via CLI

### Create a project

```shell
flyte create project --id my-project --name "My Project"
```

The `--id` is a unique identifier used in CLI commands and configuration (immutable once set). The `--name` is a human-readable display name.

You can also add a description and labels:

```shell
flyte create project \
    --id my-project \
    --name "My Project" \
    --description "ML platform workflows" \
    -l team=ml-platform \
    -l env=prod
```

Labels are specified as `-l key=value` and can be repeated.

### List projects

List all active projects:

```shell
flyte get project
```

Get details of a specific project:

```shell
flyte get project my-project
```

List archived projects:

```shell
flyte get project --archived
```

### Update a project

Update the name, description, or labels of a project:

```shell
flyte update project my-project --description "Updated description"
flyte update project my-project --name "New Display Name"
flyte update project my-project -l team=ml -l env=staging
```

> [!NOTE]
> Setting labels replaces all existing labels on the project.

### Archive a project

Archiving a project hides it from default listings but does not delete its data:

```shell
flyte update project my-project --archive
```

### Unarchive a project

Restore an archived project to active status:

```shell
flyte update project my-project --unarchive
```

## Listing projects programmatically

You can list and retrieve projects from Python using `flyte.remote.Project`:

```python
import flyte

flyte.init_from_config()

# Get a specific project
project = flyte.remote.Project.get(name="my-project")

# List active projects (pass archived=True to list archived projects instead)
for project in flyte.remote.Project.listall():
    print(project.to_dict())

# List with filtering and sorting
for project in flyte.remote.Project.listall(sort_by=("created_at", "desc")):
    print(project.to_dict())
```

Both `get()` and `listall()` support async execution via `.aio()`:

```python
project = await flyte.remote.Project.get.aio(name="my-project")
```

> [!NOTE]
> `flyte.remote.Project` also has `create()`, `update()`, `archive()`, and `unarchive()` methods. The `flyte create project` and `flyte update project` commands call `create()` and `update()`.

## Managing projects via the UI

{{< variant flyte >}}
{{< markdown >}}
When you log in to your {{< key product_name >}} instance, you land on the **Projects** page, which lists all projects in your organization. By default, the domain is set to `development`. You can change the active domain using the selector in the top left.
{{< /markdown >}}
{{< /variant >}}
{{< variant union >}}
{{< markdown >}}
When you log in to your {{< key product_name >}} instance, you land on the **Home** page. Open **Projects** in the left sidebar to see all projects in your organization. By default, the domain is set to `development`. You can change the active domain using the selector at the top of the **Projects** page.
{{< /markdown >}}
{{< /variant >}}

{{< variant flyte >}}
{{< markdown >}}
A **Recently viewed** list on the left sidebar provides quick access to your most commonly used projects.
{{< /markdown >}}
{{< /variant >}}

{{< variant union >}}
{{< markdown >}}
The left sidebar stays in place as you move around the UI. It shows organization pages with a **Recently viewed** list of projects, the open project's pages, or the **Settings** pages, which the gear icon at the bottom of the sidebar opens.
To search, use the search control at the top of the sidebar or press Command+K (macOS) or Ctrl+K. Search finds projects and pages. When a project is open, it also finds that project's runs, tasks, and apps in the selected domain.
{{< /markdown >}}
{{< /variant >}}

From the project list you can:

* **Open a project**: Select a project from the list to navigate to it.
* **Create a project**: Click **+ New project** in the top right. In the dialog, specify a name and description. The project will be created across all three domains.
* **Archive a project**: Click the three-dot menu on a project's entry and select **Archive project**.

## Domains

Domains provide environment separation within each project. The three domains are:

| Domain | Purpose |
|--------|---------|
| `development` | For iterating on workflows during active development. |
| `staging` | For testing workflows before promoting to production. |
| `production` | For production workloads. |

Domains are predefined and cannot be created, renamed, or deleted.

### Targeting a domain

Set the default domain in your configuration file:

```yaml
task:
  domain: development
```

Or override per command:

```shell
flyte run --domain staging hello.py main
```

When using `flyte deploy`, the domain determines where the deployed workflows will execute:

```shell
flyte deploy --project my-project --domain production --all workflows
```

---
title: How task deployment works
description: What flyte deploy and flyte.deploy do under the hood.
icon: gear
weight: 5
variants: +flyte +union
---

# How task deployment works

This section explains how the `flyte deploy` command and the `flyte.deploy()` SDK function work under the hood to deploy tasks to your Flyte backend.

When you perform a deployment, here's what happens:

## 1. Module loading and task environment discovery

In the first step, Flyte determines which files to load in order to search for task environments, based on the command-line options provided:

### Single file (default)

```bash
flyte deploy my_example.py env
```

- The file `my_example.py` is executed,
- All declared `TaskEnvironment` objects in the file are instantiated,
  but only the one assigned to the variable `env` is selected for deployment.

### `--all` option

```bash
flyte deploy --all my_example.py
```

- The file `my_example.py` is executed,
- All declared `TaskEnvironment` objects in the file are instantiated and selected for deployment.
- No specific variable name is required.

### `--recursive` option

```bash
flyte deploy --recursive ./directory
```

- The directory is recursively traversed and all Python files are executed and all `TaskEnvironment` objects are instantiated.
- All `TaskEnvironment` objects across all files are selected for deployment.

## 2. Task analysis and serialization

- For every task environment selected for deployment, all of its tasks are identified.
- Task metadata is extracted: parameter types, return types, and resource requirements.
- Each task is serialized into a Flyte `TaskTemplate`.
- Dependency graphs between environments are built (see below).

## 3. Task environment dependency resolution

In many cases, a task in one environment may invoke a task in another environment, establishing a dependency between the two environments.
For example, if `env_a` has a task that calls a task in `env_b`, then `env_a` depends on `env_b`.
This means that when deploying `env_a`, `env_b` must also be deployed to ensure that all tasks can be executed correctly.

To handle this, `TaskEnvironment`s can declare dependencies on other `TaskEnvironment`s using the `depends_on` parameter.
During deployment, the system performs the following steps to resolve these dependencies:

1. Starting with specified environment(s)
2. Recursively discovering all transitive dependencies
3. Including all dependencies in the deployment plan
4. Processing dependencies depth-first to ensure correct order

```python
# Define environments with dependencies
prep_env = flyte.TaskEnvironment(name="preprocessing")
ml_env = flyte.TaskEnvironment(name="ml_training", depends_on=[prep_env])
viz_env = flyte.TaskEnvironment(name="visualization", depends_on=[ml_env])

# Deploy only viz_env - automatically includes ml_env and prep_env
deployment = flyte.deploy(viz_env, version="v2.0.0")

# Or deploy multiple environments explicitly
deployment = flyte.deploy(prep_env, ml_env, viz_env, version="v2.0.0")
```

For detailed information about working with multiple environments, see [Multiple Environments](../task-configuration/multiple-environments).

## 4. Code bundle creation and upload

Once the task environments and their dependencies are resolved, Flyte proceeds to package your code into a bundle based on the `copy_style` option:

### `--copy-style loaded_modules` (default)

This is the smart bundling approach. It starts from the Python modules that were imported during the task environment discovery phase.
It examines the runtime module registry (`sys.modules`) and keeps only those modules that meet specific criteria:
they must have source files located within your project directory (not in system locations like `site-packages`), and they must not be part of the Flyte SDK itself.
When `ruff` 0.14.11 or later is on your `PATH`, Flyte also adds every project file reachable from those modules through `ruff analyze graph` import edges, including imports inside functions and under `if TYPE_CHECKING:` that never ran during discovery.
With `ruff` 0.14.6 to 0.14.10, Flyte runs the same analysis, but those releases can miss imports between top-level modules in your project root, so modules imported there only inside functions may be left out.
If `ruff` is missing or older than 0.14.6, the bundle holds only the modules found in `sys.modules`.
This selective approach results in smaller, faster-to-upload bundles that contain exactly the code needed to run your tasks, making it ideal for most development and production scenarios.

### `--copy-style all`

This bundling strategy takes a directory-walking approach, recursively traversing your project directory and including every file except those matched by the standard ignore list (such as `.git` and `__pycache__`), your `.gitignore`, or a `.flyteignore` file.
Unlike the smart bundling that only includes imported Python modules, this method captures all project files regardless of whether they were imported during discovery.
This is particularly useful for projects that use dynamic imports, load configuration files or data assets at runtime, or have dependencies that aren't captured through normal Python import mechanisms.

### `--copy-style none`

This option completely skips code bundle creation, meaning no source code is packaged or uploaded to cloud storage.
When using this approach, you must provide an explicit version parameter since there's no code bundle to generate a version from.
This strategy is designed for scenarios where your code is already baked into custom container images, eliminating the need for separate code injection during task execution.
It results in the fastest deployment times but requires more complex image management workflows.

### `--root-dir` option

By default, Flyte uses your current working directory as the root for code bundling.
You can override this with `--root-dir` to specify a different base directory - particularly useful for monorepos or when deploying from subdirectories. This affects all copy styles: `loaded_modules` will look for imported modules relative to the root directory, `all` will walk the directory tree starting from the root, and the root directory setting works with any copy style. See the [Deploy command options](./deploy-command-options#--root-dir) for detailed usage examples.

After the code bundle is created (if applicable), it is uploaded to a cloud storage location (like S3 or GCS) accessible by your Flyte backend. It is now ready to be run.

## 5. Image building

If your `TaskEnvironment` specifies [custom images](../task-configuration/container-images), Flyte builds and pushes container images before deploying tasks.
The build process varies based on your configuration and backend type:

### Local image building

{{< variant flyte >}}
{{< markdown >}}
When `image.builder` is set to `local` in [your `config.yaml`](../../get-started/run-modes/running-devbox#configure), images are built on your local machine using Docker. This approach:
{{< /markdown >}}
{{< /variant >}}
{{< variant union >}}
{{< markdown >}}
When `image.builder` is set to `local` in [your `config.yaml`](../../get-started/run-modes/running-remote), images are built on your local machine using Docker. This approach:
{{< /markdown >}}
{{< /variant >}}

- Requires Docker to be installed and running on your development machine
- Uses Docker BuildKit to build images from generated Dockerfiles or your custom Dockerfile
- Pushes built images to the container registry specified in your `Image` configuration
- Is one of the two options available for Flyte OSS instances (the other is `local-podman`, below)

When `image.builder` is set to `local-podman` (requires flyte 2.10.6 or later), images are built and pushed on your local machine with Podman instead of Docker. Podman must be on your `PATH`. See [Local image building](../task-configuration/container-images#local-image-building).

### Remote image building

{{< variant flyte >}}
{{< markdown >}}
When `image.builder` is set to `remote` in your `config.yaml`, images are built on cloud infrastructure. This approach:
{{< /markdown >}}
{{< /variant >}}
{{< variant union >}}
{{< markdown >}}
When `image.builder` is set to `remote` in [your `config.yaml`](../../get-started/run-modes/running-remote), images are built on cloud infrastructure. This approach:
{{< /markdown >}}
{{< /variant >}}

- Builds images using Union's ImageBuilder service (currently only available for Union backends, not OSS Flyte)
- Requires no local Docker installation or configuration
- Can push to Union's internal registry or external registries you specify
- Provides faster, more consistent builds by leveraging cloud resources

> [!NOTE]
> Remote building is currently exclusive to Union backends. OSS Flyte installations must use `local` or `local-podman`.

## 6. Source-code link discovery

While each task is being serialized in step 2, Flyte attempts to attach a link from the task back to the source line of its Python function.
The link is rendered next to the task description in the UI, so anyone viewing a deployed task can jump directly to the code that defines it.

This is fully automatic. There is no decorator argument, no config flag, and no opt-in step. If the conditions below are met, the link appears.

### How the link is built

Flyte inspects the local repository at deploy time using the standard `git` CLI:

- The repository root and current commit SHA are read via `git rev-parse`, the working-tree-clean status via `git status --porcelain`, and the remote push URL via `git remote get-url --push`.
- The file path is taken from the task function's `__code__.co_filename`, made relative to the repo root.
- The line number is the line of the function definition (the line just after the `@env.task` decorator).
- For a GitHub remote, the URL takes the form `https://github.com/<owner>/<repo>/blob/<sha>/<file>#L<line>`. GitLab uses the equivalent `/-/blob/` form.

The `#L<line>` anchor is only included when the working tree is clean. A dirty tree still produces a valid blob URL, but without the line jump, because the local file may no longer match the committed file.

### Conditions

For the link to appear, all of the following must hold:

- The `git` CLI is installed and the directory you deploy from is inside a git repository.
- The repository has a remote. The push URL of `origin` is preferred; otherwise the first remote, alphabetically, is used.
- The remote host is `github.com` or `gitlab.com`. Other hosts (Bitbucket, self-hosted Gitea, GitHub Enterprise on a custom domain, etc.) currently produce no link.
- The task's source file lives under the repository root.

If any condition fails, the deploy still succeeds: only the source-code link is omitted.

> [!NOTE]
> Flyte does not check whether the current commit has been pushed.
> If you deploy from a clean local commit that is not yet on the remote, the URL will resolve to a missing SHA on GitHub or GitLab.
> Push your commit before deploying if you want the link to be followable.

For private repositories, the link is still generated; viewers need to be authenticated to the host to follow it.

See `flyte.git.GitStatus` for the underlying API.

## Understanding option relationships

It's important to understand how the various deployment options work together.
The **discovery options** (`--recursive` and `--all`) operate independently of the **bundling options** (`--copy-style`),
giving you flexibility in how you structure your deployments.

Environment discovery determines which files Flyte will examine to find `TaskEnvironment` objects,
while code bundling controls what gets packaged and uploaded for execution.
You can freely combine these approaches.
For example, discovering environments recursively across your entire project while using smart bundling to include only the necessary code modules.

When multiple environments are discovered, they all share the same code bundle, which is efficient for related services or components that use common dependencies:

```bash
flyte deploy --recursive --copy-style loaded_modules ./project
```

> [!NOTE]
> All discovered environments share the same code bundle.

For a full overview of all deployment options, see [Deploy command options](../../../api-reference/flyte-cli#flyte-deploy).

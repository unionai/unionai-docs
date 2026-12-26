---
title: Container images
description: Specify the container image a task runs in, and how to build one.
icon: box-seam
weight: 1
variants: +flyte +union
---

# Container images

The `image` parameter of the [`TaskEnvironment`](../../../api-reference/flyte-sdk/flyte/taskenvironment) is used to specify a container image.
Every task defined using that `TaskEnvironment` will run in a container based on that image.

If a `TaskEnvironment` does not specify an `image`, it will use the default Flyte image ([`ghcr.io/flyteorg/flyte:py{python-version}-v{flyte_version}`](https://github.com/orgs/flyteorg/packages/container/package/flyte)).

{{< note >}}
In Flyte 1 the container image was defined with `ImageSpec` (the `flytekit.ImageSpec` API). Flyte 2 uses `flyte.Image`, described below.
{{< /note >}}

## Specifying your own image directly

You can directly reference an image by URL in the `image` parameter, like this:

```python
env = flyte.TaskEnvironment(
    name="my_task_env",
    image="docker.io/myorg/myimage:mytag"
)
```

This works well if you have a pre-built image available in a public registry like Docker Hub or in a private registry that your Union/Flyte instance can access.

## Specifying your own image with the `flyte.Image` object

You can also construct an image programmatically using the `flyte.Image` object.

The `flyte.Image` object provides a fluent interface for building container images: start with a `from_*` base constructor, then customize with `with_*` methods. Each method returns a new immutable `Image`.

For a complete list of all available methods and their parameters, see the [`Image` API reference](../../../api-reference/flyte-sdk/flyte/image).

Here are some examples of the most common patterns for building images with `flyte.Image`.

## Example: Defining a custom image with `Image.from_debian_base`

The `[[Image.from_debian_base()]]` provides the default Flyte image as the base.
This image is itself based on the official Python Docker image, with the Flyte SDK pre-installed.
Images for `flyte` 2.16.0 or later are based on `python:{version}-slim-trixie` (Debian 13).
Images for earlier releases, such as one you pin with `flyte_version="2.15.1"`, are based on `python:{version}-slim-bookworm`.
On a trixie-based image, packages you install with `apt` come from Debian 13 (trixie), so a package that trixie removed or renamed fails the build.
Starting there, you can layer additional features onto your image.
For example:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/container-images/from_debian_base.py" lang="python" >}}

Default images for `flyte` 2.15 and later require Python 3.11 or later. With `flyte` 2.15.1 or later, `from_debian_base()` raises a `ValueError` for a `python_version` below 3.11, unless you also pass `flyte_version` or `install_flyte=False` (which builds the image without Flyte).
The 2.14 releases were the last with Python 3.10 images. To keep Python 3.10, pin one of them, for example `Image.from_debian_base(python_version=(3, 10), flyte_version="2.14.1")`, and install the same `flyte` release locally.

> [!NOTE]
> A registry is only needed when the image is **built locally** (it's where the built image is pushed); it isn't required when using the Union backend `ImageBuilder`, which builds on the cluster.
> The easiest way to set it is once in your config, `image.registry` (or the `FLYTE_IMAGE_REGISTRY` environment variable), so you don't have to repeat it in every `Image`. Set `registry=` on an `Image` only to override. See [Image building](#image-building).

## Example: Defining an image based on uv script metadata

Another common technique for defining an image is to use [`uv` inline script metadata](https://docs.astral.sh/uv/guides/scripts/#declaring-script-dependencies) to specify your dependencies right in your Python file and then use the `flyte.Image.from_uv_script()` method to create a `flyte.Image` object.
The `from_uv_script` method starts from `python:{version}-slim-trixie` (`-slim-bookworm` before `flyte` 2.16.0) without the Flyte SDK and adds the dependencies specified in the `uv` metadata.
For example:

{{< code file="/unionai-examples/v2/user-guide/task-configuration/container-images/from_uv_script.py" lang="python" >}}

The advantage of this approach is that the dependencies used when running a script locally and when running it on the Flyte/Union backend are always the same (as long as you use `uv` to run your scripts locally).
This means you can develop and test your scripts in a consistent environment, reducing the chances of encountering issues when deploying to the backend.

> [!NOTE]
> When using `uv` metadata in this way, be sure to include the `flyte` package in your `uv` script dependencies.
> This will ensure that `flyte` is installed when running the script locally using `uv run`.
> The image that `from_uv_script()` builds doesn't otherwise include `flyte`, so the uv script dependencies are also what installs `flyte` on the Flyte/Union backend.

## Customizing an image with `with_*` methods

Images from `from_debian_base()` and `from_uv_script()` are *extendable*: you can layer additional customizations on top using the `with_*` methods. (Images from `from_base()` and `from_dockerfile()` are **not** extendable &mdash; calling a `with_*` method on one raises an error. Customize a `from_dockerfile()` image in its Dockerfile. To add layers to a `from_base()` image, clone it first, as shown in [Starting from an existing image](#starting-from-an-existing-image).)
Each method returns a new `flyte.Image`, so you can chain them together in a fluent style:

```python
import flyte
from flyte import Image

image = (
    Image.from_debian_base()
    .with_apt_packages("git", "vim")
    .with_pip_packages("pandas", "numpy")
    .with_env_vars({"MY_ENV_VAR": "my_value"})
    .with_commands(["echo 'building image'"])
)

env = flyte.TaskEnvironment(name="my_env", image=image)
```

The available customization methods are:

| Method | Description |
|---|---|
| `flyte.Image.with_pip_packages()` | Install one or more packages with `pip` (supports `index_url`, `extra_index_urls`, `pre` for pre-releases, and `secret_mounts` for private indexes). |
| `flyte.Image.with_apt_packages()` | Install one or more system packages with `apt`. |
| `flyte.Image.with_requirements()` | Install Python dependencies from a `requirements.txt` file. |
| `flyte.Image.with_uv_project()` | Install dependencies from a `pyproject.toml` + `uv.lock` pair. |
| `flyte.Image.with_poetry_project()` | Install dependencies from a `pyproject.toml` + `poetry.lock` pair. |
| `flyte.Image.with_pixi_project()` | Install dependencies from a [pixi](https://pixi.sh) project (conda and PyPI packages) defined in a `pixi.toml`, or a `pyproject.toml` with a `[tool.pixi]` section. |
| `flyte.Image.with_source_file()` | Copy a single local file into the image. |
| `flyte.Image.with_source_folder()` | Copy a local directory into the image. |
| `flyte.Image.with_commands()` | Run additional shell commands during the build (do not prefix them with `RUN`). |
| `flyte.Image.with_env_vars()` | Set environment variables in the image. |
| `flyte.Image.with_workdir()` | Set the working directory in the image. |
| `flyte.Image.with_dockerignore()` | Point at a `.dockerignore` file to exclude paths from the build context. |

For the full signature of each method, see the [`Image` API reference](../../../api-reference/flyte-sdk/flyte/image).

> [!NOTE]
> The `with_*` methods that install Python dependencies (`with_pip_packages`, `with_requirements`, `with_uv_project`, `with_poetry_project`) cannot be combined with a conda-based image.

### Installing dependencies from a `uv` or Poetry project

If your project already declares its dependencies in a `pyproject.toml`, you can install them directly into the image rather than listing packages individually.
Use `flyte.Image.with_uv_project()` for a `uv.lock` or `flyte.Image.with_poetry_project()` for a `poetry.lock`:

```python
from pathlib import Path

from flyte import Image

image = (
    Image.from_debian_base(install_flyte=False)
    .with_apt_packages("git")
    .with_uv_project(
        pyproject_file=Path("pyproject.toml"),
        uvlock=Path("uv.lock"),
    )
)
```

By default only the dependencies are installed. To also install the project itself as a package, pass `project_install_mode="install_project"`.

### Installing dependencies from a pixi project

If your dependencies are managed with [pixi](https://pixi.sh) (conda and PyPI packages together), use `[[Image.with_pixi_project()]]` to build the image from a pixi manifest.
The manifest is resolved and installed with `pixi install` at build time, and the resulting pixi environment becomes the image's runtime environment:

```python
from flyte import Image

image = (
    Image.from_debian_base()
    .with_pixi_project("pixi.toml")
)
```

The manifest argument can be a `pixi.toml` file, a `pyproject.toml` with a `[tool.pixi]` section, or the project directory containing either.
When a `pixi.lock` sits next to the manifest, the build uses `pixi install --locked` so it reproduces the lock exactly.
By default only the manifest and lock file are copied into the image; pass `project_install_mode="install_project"` to copy the whole project directory (use this when the manifest installs the project itself, for example a `pyproject.toml` that declares the project as an editable dependency).

Three things to keep in mind:

* **`flyte` must be present in the pixi environment.** After this layer the pixi environment replaces the image's virtualenv as the runtime, so tasks run only if `flyte` is installed in it. Declare `flyte` in the manifest (for example under `[pypi-dependencies]`), or add `.with_pip_packages("flyte")` after the pixi layer (it installs into the pixi environment). The environment must also provide `python`.
* **`platforms` must cover every build architecture.** A multi-architecture image (`linux/amd64` plus `linux/arm64`) needs `platforms = ["linux-64", "linux-aarch64"]` in the manifest, or `pixi install` fails for the missing architecture at build time.
* **GPU-less builders with a CUDA manifest.** If the manifest declares a CUDA `[system-requirements]` and image builds run on machines without a GPU, set `.with_env_vars({"CONDA_OVERRIDE_CUDA": "<version>"})` before the pixi layer so install-time validation of the `__cuda` virtual package succeeds.

For the full parameter list (`environment`, `extra_args`, `secret_mounts`, `project_install_mode`), see the [`Image` API reference](../../../api-reference/flyte-sdk/flyte/image#with_pixi_project).

### Copying local files into the image

Use `flyte.Image.with_source_file()` to copy a single file, or `flyte.Image.with_source_folder()` to copy a directory, into the image:

```python
from pathlib import Path

from flyte import Image

image = (
    Image.from_debian_base()
    .with_source_file(Path("config.yaml"), dst="/app/config.yaml")
    .with_source_folder(Path("./src"), dst="/app/src")
)
```

## More ways to define a base image

Beyond `from_debian_base` and `from_uv_script`, `flyte.Image` provides several other base constructors.

### Starting from an existing image

If you already have a pre-built image in a registry, use `flyte.Image.from_base()` to use it as the starting point:

```python
from flyte import Image

image = Image.from_base("ghcr.io/my-org/my-base-image:latest")
```

> [!NOTE]
> An image from `from_base()` is **not extendable** by default &mdash; chaining `with_*` methods onto it raises an error. To add layers, first clone it with a `name` and `extendable=True`, then chain as usual:
>
> ```python
> image = Image.from_base("ghcr.io/my-org/my-base-image:latest").clone(name="my-image", extendable=True).with_pip_packages("pandas")
> ```
>
> Otherwise, bake any extra dependencies into the pre-built image itself, or start from `from_debian_base()` / `from_uv_script()`.

You can also use `flyte.Image.clone()` to reuse an existing image definition while overriding its registry, name, Python version, or extendability:

```python
from flyte import Image

image = Image.from_base("ghcr.io/my-org/my-base-image:latest").clone(name="my-flyte-image")
```

### Building from a Dockerfile

If you need full control over the build, use `flyte.Image.from_dockerfile()` to build the image from a Dockerfile you provide:

```python
from pathlib import Path

from flyte import Image

image = Image.from_dockerfile(
    file=Path("Dockerfile").absolute(),
    registry="ghcr.io/my-org",
    name="my-image",
)
```

> [!NOTE]
> Because Flyte does not parse the Dockerfile, you cannot layer additional `with_*` methods on top of a `from_dockerfile()` image — put all of your build logic into the Dockerfile itself.
> Use an absolute `Path` for the Dockerfile; the build context is the directory containing it.

### Referencing an image defined in configuration

Use `flyte.Image.from_ref_name()` to reference an image by a name defined in your configuration, rather than hard-coding it in your task code.
This lets you swap images without changing code:

```python
import flyte

env = flyte.TaskEnvironment(
    name="my_env",
    image=flyte.Image.from_ref_name("custom-image"),
)
```

The named references are supplied at initialization — either in your `config.yaml`:

```yaml
image:
  image_refs:
    custom-image: ghcr.io/flyteorg/flyte:py{python-version}-v{flyte_version}
```

or through `flyte.init_from_config()`:

```python
flyte.init_from_config(images=("custom-image=ghcr.io/flyteorg/flyte:py{python-version}-v{flyte_version}",))
```

Calling `flyte.Image.from_ref_name()` with no argument references the image named `default`.

## Using different images for different tasks

A single project can use multiple images: each `flyte.TaskEnvironment` specifies its own image, so tasks in different environments run in different containers.
This is useful when, for example, a data-preparation task needs only a lightweight image while a training task needs a large GPU image.

```python
import flyte
from flyte import Image

prep_image = Image.from_debian_base().with_pip_packages("pandas", "pyarrow")
train_image = Image.from_debian_base().with_pip_packages("torch")

prep_env = flyte.TaskEnvironment(name="prep", image=prep_image)
train_env = flyte.TaskEnvironment(name="train", image=train_image, depends_on=[prep_env])


@prep_env.task
async def prepare(data: str) -> str:
    return data


@train_env.task
async def train(data: str) -> str:
    return data
```

> [!NOTE]
> For patterns where each team fully owns and builds its own image (rather than layering with `flyte.Image`), see [Bring your own image](../../project-patterns/bring-your-own-image).

## Image building

There are two ways that the image can be built:

* If you are running a Flyte OSS instance then the image is built locally on your machine and pushed to a container registry that your cluster can pull from.
* If you are running a Union instance, the image can be built locally, as with Flyte OSS, or using the Union `ImageBuilder`, which runs remotely on Union's infrastructure (no registry required).

**Setting the registry for local builds.** Rather than repeat a registry in every `Image` definition, set it once, globally, in any of these ways:

* **Config file**: add a `registry` key under `image:` in your `config.yaml`:

  ```yaml
  image:
    registry: ghcr.io/my-org
  ```

* **Environment variable**: set `FLYTE_IMAGE_REGISTRY=ghcr.io/my-org`.
* **CLI**: pass `--registry` when generating the config: `flyte create config --registry ghcr.io/my-org`. (The `--registry` flag requires flyte 2.5.9 or later; the `image.registry` config key and `FLYTE_IMAGE_REGISTRY` variable also require 2.5.9.)

Any of these sets the base registry for all image builds, so your `Image` definitions can omit `registry=` entirely. Set `registry=` on an individual `Image` only to override the global value.

### Configuring the `builder`

{{< variant flyte >}}
{{< markdown >}}
[Earlier](../../get-started/run-modes/running-devbox#configure), we discussed the `image.builder` property in the `config.yaml`.
{{< /markdown >}}
{{< /variant >}}
{{< variant union >}}
{{< markdown >}}
[Earlier](../../get-started/run-modes/running-remote), we discussed the `image.builder` property in the `config.yaml`.
{{< /markdown >}}
{{< /variant >}}

For Flyte OSS instances, this property must be set to `local` or `local-podman`.

For Union instances, this property can be set to `remote` to use the Union `ImageBuilder`, or `local` or `local-podman` to build the image locally on your machine.

### Local image building

When `image.builder` in the `config.yaml` is set to `local`, `flyte.run()` does the following:

* Builds the image with your local Docker installation, using the layers in your `Image` definition.
* Pushes the image to the configured registry (`image.registry`, or a per-`Image` `registry=`).
* Deploys your code to the backend.
* Kicks off the execution of your workflow
* Before the task that uses your custom image is executed, the backend pulls the image from the registry to set up the container.

You must ensure that:

* Docker is running on your local machine.
* You have successfully run `docker login` to that registry from your local machine (For example GitHub uses the syntax `echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin`)
* Your Union/Flyte installation has read access to that registry.

To build with Podman instead of Docker, set `image.builder` to `local-podman` (requires flyte 2.10.6 or later). The image is built with `podman build` and pushed with `podman push` (`podman manifest push` for a multi-platform image). In place of the Docker requirements above, make sure that Podman is on your `PATH`, that a Podman machine is running on macOS and Windows (`podman machine start`), and that you have run `podman login` to the registry.

> [!NOTE]
> If you are using the GitHub container registry (`ghcr.io`)
> note that images pushed there are private by default.
> You may need to go to the image URI, click **Package Settings**, and change the visibility to public in order to access the image.
>
> Other registries (such as Docker Hub) require that you pre-create the image repository before pushing the image.
> In that case you can set it to public when you create it.
>
> Public images are on the public internet and should only be used for testing purposes.
> Do not place proprietary code in public images.

### Remote `ImageBuilder`

`ImageBuilder` is a service provided by Union that builds container images on Union's infrastructure and provides an internal container registry for storing the built images.

When `image.builder` in the `config.yaml` is set to `remote` (and you are running Union.ai), `flyte.run()` does the following:

* Builds the Docker image on your Union instance with `ImageBuilder`.
* Pushes the image to a registry
  * If you did not specify a `registry` in the `Image` definition, it pushes to the internal registry in your Union instance.
  * If you did specify a `registry`, it pushes to that registry. Be sure to also set the `registry_secret` parameter in the `Image` definition to enable `ImageBuilder` to authenticate to that registry (see [below](#imagebuilder-with-external-registries)).
* Deploys your code to the backend.
* Kicks off the execution of your workflow.
* Before the task that uses your custom image is executed, the backend pulls the image from the registry to set up the container.

There is no set up of Docker nor any other local configuration required on your part.

{{< variant union >}}
{{< markdown >}}
While an image builds, its build run shows each completed build step as a child action, with its start time and duration.
Open the build run from the URL printed after `Started build at:` to see which steps are slow before the build finishes.
Steps are BuildKit operations, not image layers: source downloads and the image export appear alongside the commands from your `Image` definition.
A step served from the build cache has `[cached]` after its name, and steps that run in parallel overlap, so their durations don't add up to the build's total time.
Step records are best effort and can be missing, most often the final export step. The build logs remain the complete record.
Recent image builder versions put the steps in a group for each attempt, starting with `Attempt 1`, so a retried build shows each attempt's steps separately. Earlier versions list the steps of all attempts together under the build run.
A retry never uses an earlier attempt's step records to skip work: it runs the build again, and only steps served from the build cache are skipped.
{{< /markdown >}}
{{< /variant >}}

{{< variant union >}}
{{< markdown >}}
When fast cold boot is enabled for your data plane, images built by `ImageBuilder` also start in seconds on a fresh node, because the node reads files from the image on demand instead of pulling every layer first. See [Fast cold boot](./fast-cold-boot).
{{< /markdown >}}
{{< /variant >}}

> [!NOTE]
> The Flyte SDK checks whether the image builder is enabled for your cluster by verifying that the `build-image` task is deployed in the `system` project within the `production` domain.
> If you are using custom roles and policies, ensure that users are granted the `view_flyte_inventory` action for the `production/system` project-domain pair.
> See [User management]({{< docs_home union v2 >}}/user-guide/user-management) for creating and assigning custom roles and policies.

#### ImageBuilder with external registries

If you are want to push the images built by `ImageBuilder` to an external registry, you can do this by setting the `registry` parameter in the `Image` object.
You will also need to set the `registry_secret` parameter to provide the secret needed to push and pull images to the private registry.
For example:

```python
# Add registry credentials so the Union remote builder can pull the base image
# and push the resulting image to your private registry.
image = flyte.Image.from_base("registry.example.com/my-org/my-private-image:latest").clone(
    name="my-image",
    registry="registry.example.com/my-org",
    registry_secret="my-secret",
)

# Reference the same secret in the TaskEnvironment so Flyte can pull the image at runtime.
env = flyte.TaskEnvironment(
    name="my_task_env",
    image=image,
    secrets="my-secret"
)
```

The value of the `registry_secret` parameter must be the name of a Flyte secret of type `image_pull` that contains the credentials needed to access the private registry. It must match the name specified in the `secrets` parameter of the `TaskEnvironment` so that Flyte can use it to pull the image at runtime.

To create an `image_pull` secret for the remote builder and the task environment, run the following command:

```bash
flyte create secret --type image_pull my-secret --from-file ~/.docker/config.json
```

The format of this secret matches the standard Kubernetes [image pull secret](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/#log-in-to-docker-hub), and should look like this:

```json
{
  "auths": {
    "registry.example.com": {
      "auth": "base64-encoded-auth"
    }
  }
}
```

> [!NOTE]
> The `auth` field contains the base64-encoded credentials for your registry (username and password or token).

#### Pulling a private base image with a credential helper

`ImageBuilder` only authenticates to its own default registry.
If your base image lives in any other private registry, `ImageBuilder` pulls it anonymously and the build fails with `401 Unauthorized`, even if registry permissions or IAM policies allow access, because no credentials are sent at all.
To fix this, pass an `image_pull` secret as `registry_secret`. The secret can hold either:

* **Static credentials**, as shown in the previous section. This works with any registry, but you have to rotate the credentials when they expire.
* **A credential helper mapping**, which stores no credentials. `ImageBuilder` runs the helper on every build to fetch a fresh token with the data plane's own cloud identity, so there is nothing to rotate.
  This works only when the registry is on the same cloud provider as your data plane.

Credential helpers are supported for Amazon ECR, for example a base image in a different AWS account from your data plane.
For registries on other clouds, use static credentials.

##### Amazon ECR in another AWS account

This setup uses the [`ecr-login` credential helper](https://github.com/awslabs/amazon-ecr-credential-helper).
A static ECR token would expire after 12 hours.

1. In the AWS account that owns the image, add a repository policy that lets your data plane's account pull from it (replace `<DATA_PLANE_ACCOUNT_ID>`):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AllowDataPlanePull",
         "Effect": "Allow",
         "Principal": {
           "AWS": "arn:aws:iam::<DATA_PLANE_ACCOUNT_ID>:root"
         },
         "Action": [
           "ecr:BatchCheckLayerAvailability",
           "ecr:BatchGetImage",
           "ecr:GetDownloadUrlForLayer"
         ]
       }
     ]
   }
   ```

2. Save a Docker config file, `config.json`, that maps the registry to the `ecr-login` helper.
   Replace `<AWS_ACCOUNT_ID>` and `<AWS_REGION>` with the account and region that own the image.
   It contains no credentials. List more registries under `credHelpers` if you pull from several accounts.

   ```json
   {
     "auths": {},
     "credHelpers": {
       "<AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com": "ecr-login"
     }
   }
   ```

3. Store the file as an `image_pull` secret:

   ```bash
   flyte create secret --type image_pull ecr-cross-account --from-file config.json
   ```

   If your organization has more than one cluster pool, add `--cluster-pool <POOL_NAME>`.

4. Pass the secret to `ImageBuilder` with `registry_secret`.
   `from_base()` doesn't accept a secret, so set it on `clone()`, which you already need in order to add layers on top of the base image:

   ```python
   image = (
       flyte.Image.from_base("<AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/<REPOSITORY>:<TAG>")
       .clone(name="my-image", registry_secret="ecr-cross-account", extendable=True)
       .with_pip_packages("flyte", "pandas")
   )

   env = flyte.TaskEnvironment(name="my_task_env", image=image)
   ```

   Leave `registry` unset so the built image is pushed to your Union instance's default registry, as usual.
   Tasks pull it from there, so the `TaskEnvironment` doesn't need the secret.

{{< variant union >}}
{{< markdown >}}
#### Image retention

Images that `ImageBuilder` pushes to your Union instance's default registry may not stay there forever.
In a Union-Managed deployment, Union.ai can set a retention rule on that registry. Whether it does, and which rule applies, depends on how Union.ai provisioned your data plane. Where the default rule applies, it depends on the cloud:

* **AWS**: an image is archived after 60 days without a pull. An archived image can't be pulled, and it is deleted 90 days after it was archived. An image that tasks keep pulling is never archived.
* **GCP**: an image is deleted 30 days after it was pushed, whether or not tasks still use it.
* **Azure**: an image is deleted once it hasn't been modified for 30 days, whether or not tasks still use it. Pulling an image doesn't count as a modification.

Union.ai can set a different retention period for your organization, or turn expiry off. A period set this way replaces the 60-day window on AWS and the 30-day window on GCP and Azure.
Retention isn't a console setting. Contact Union.ai support to find out the rule for your data plane, to change its period, or to restore an archived image on AWS before it is deleted.

In a Self-Managed deployment, you create and manage the registry, and its own lifecycle settings decide how long images are kept.
The same applies to images pushed to a registry you set with `registry`, and to images you build locally.

If a task's image has been archived or deleted, the task can't start: Kubernetes can't pull the image and reports `ImagePullBackOff`, and the task fails without running your code.
To rebuild the image, call `flyte.build()` on it with `force=True`, then run the task again. `force=True` skips the check for an existing image and the cached result of the earlier build, and builds the image again.
If the task runs in a cluster pool other than your default one, also pass `queue` with a queue from that pool. `flyte.build()` builds the image for the pool of the queue you pass, and when `queue` isn't set it uses the current run's queue, not the task's.

The rebuilt image has the same tag as the deployed task's image only if you build it from the same inputs.
`flyte.build()` can't build an image that uses `with_code_bundle()`: it raises `ValueError: root_dir not set for CodeBundleLayer`, because only `flyte deploy` and `flyte run` resolve that layer.
If the image's definition or the files it copies have changed, or if the image uses `with_code_bundle()`, deploy the task again so that it references a newly built image.
If the image's inputs haven't changed, the redeployed task uses the same tag, so check that the task's image can be pulled before you rely on it.
{{< /markdown >}}
{{< /variant >}}

### Install private PyPI packages

To install Python packages from a private PyPI index (for example, from GitHub), you can mount a secret to the image layer.
This allows your build to authenticate securely during dependency installation.
For example:

```python
private_package = "git+https://$GITHUB_PAT@github.com/pingsutw/flytex.git@2e20a2acebfc3877d84af643fdd768edea41d533"
image = (
    Image.from_debian_base()
    .with_apt_packages("git")
    .with_pip_packages(private_package, pre=True, secret_mounts=Secret("GITHUB_PAT"))
)
```

---
title: Task environments
description: The container image, resources, and secrets a group of tasks runs with.
icon: box-seam
weight: 1
variants: +flyte +union
---

# Task environments

A `TaskEnvironment` defines the hardware and software environment where your tasks run. Think of it as the container configuration for your code.

## A minimal example

Here's the simplest possible task environment:

```python
import flyte

env = flyte.TaskEnvironment(name="my_env")

@env.task
def hello() -> str:
    return "Hello from Flyte!"
```

With just a `name`, you get Flyte's default container image and resource allocation. This is enough for simple tasks that only need Python and the Flyte SDK.

## What a task environment controls

A task environment specifies two main things:

**Hardware environment** - The compute resources allocated to each task:

- CPU cores
- Memory
- GPU type and count

**Software environment** - The container image your code runs in:

- Base image (Python version, OS)
- Installed packages and dependencies
- Environment variables

A task environment also sets other configuration for its tasks. This includes `secrets`, `env_vars`, `cache`, `reusable`, `queue`, `interruptible`, `pod_template`, `service_account`, `plugin_config` and `depends_on`. Use `env_vars` to set environment variables without changing the image.

## Configuring resources

Use the `resources` parameter to specify compute resources:

```python
env = flyte.TaskEnvironment(
    name="compute_heavy",
    resources=flyte.Resources(cpu="4", memory="16Gi"),
)
```

For GPU workloads:

```python
env = flyte.TaskEnvironment(
    name="gpu_training",
    resources=flyte.Resources(cpu="8", memory="32Gi", gpu="A10G:1"),
)
```

## Configuring container images

For tasks that need additional Python packages, specify a custom image:

```python
image = flyte.Image.from_debian_base().with_pip_packages("pandas", "scikit-learn")

env = flyte.TaskEnvironment(
    name="ml_env",
    image=image,
)
```

The image doesn't hard-code a container registry. For remote runs you set that once in your config (`image.registry`), so it stays out of your code. See [Container images](../../tasks/task-configuration/container-images) for detailed image configuration options.

## Multiple tasks, one environment

All tasks decorated with the same `@env.task` share that environment's configuration:

```python
env = flyte.TaskEnvironment(
    name="data_processing",
    resources=flyte.Resources(cpu="2", memory="8Gi"),
)

@env.task
def load_data(path: str) -> dict:
    # Runs with 2 CPU, 8Gi memory
    ...

@env.task
def transform_data(data: dict) -> dict:
    # Also runs with 2 CPU, 8Gi memory
    ...
```

This is useful when multiple tasks have similar requirements.

## Multiple environments

When tasks have different requirements, create separate environments:

```python
light_env = flyte.TaskEnvironment(
    name="light",
    resources=flyte.Resources(cpu="1", memory="2Gi"),
)

heavy_env = flyte.TaskEnvironment(
    name="heavy",
    resources=flyte.Resources(cpu="8", memory="32Gi"),
)

@light_env.task
def preprocess(data: str) -> str:
    # Light processing
    ...

@heavy_env.task
def train_model(data: str) -> dict:
    # Resource-intensive training
    ...
```

## Next steps

Now that you understand task environments, let's look at how to define [tasks](./tasks) that run inside them.

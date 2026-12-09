---
title: Get started
description: What Flyte 2 is, how to install it, the core concepts, and the ways to run your code.
icon: lightbulb
weight: 1
variants: +flyte +union
---

# Get started

> [!INFO] Try it in your browser
> Follow along with this guide in Google Colab without installing anything locally.
>
> [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/unionai/unionai-examples/blob/main/v2/user-guide/getting-started/ten_minutes_to_flyte.ipynb)

This guide covers how to build AI applications, data pipelines, and ML workflows using the Flyte 2 SDK.

Programs written using the Flyte 2 SDK can run on either a Union.ai or Flyte OSS back-end. This guide applies to both.

{{< variant union >}}
{{< markdown >}}
To try Union.ai on infrastructure you control, [run it on your machine](../../deployment/selfhosted-base/try-locally) with `flyte start onebox`, or install [Self-Hosted Base](../../deployment/selfhosted-base/_index) in your own Kubernetes cluster.
{{< /markdown >}}
{{< /variant >}}

## Pure Python, no DSL

Flyte lets you write workflows in standard Python: no domain-specific language, no special syntax, no restrictions.

In Flyte, your "workflow" is a task that calls other tasks.
Compare the same code as plain Python and as Flyte tasks. The Flyte version imports `flyte`, adds a `TaskEnvironment`, and decorates the tasks with `@env.task`. The function bodies stay the same.

{{< tabs "pure-python" >}}
{{< tab "Plain Python" >}}
{{< markdown >}}

```python
def should_process(item: str) -> bool:
    return bool(item)

async def process_item(item: str) -> str:
    return item.upper()

async def my_workflow(data: list[str]) -> list[str]:
    results = []
    for item in data:
        if should_process(item):
            result = await process_item(item)
            results.append(result)
    return results
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "Flyte" >}}
{{< markdown >}}

```python
import flyte

env = flyte.TaskEnvironment(name="my_env")

def should_process(item: str) -> bool:
    return bool(item)

@env.task()
async def process_item(item: str) -> str:
    return item.upper()

@env.task()
async def my_workflow(data: list[str]) -> list[str]:
    results = []
    for item in data:
        if should_process(item):
            result = await process_item(item)
            results.append(result)
    return results
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

You can use everything Python offers:

- **Loops and conditionals**: standard `for`, `while`, `if-elif-else`
- **Error handling**: `try/except` blocks work as expected
- **Async/await**: native Python concurrency model
- **Any library**: import and use whatever you need

This means no learning curve beyond Python itself, and no fighting a DSL when your requirements don't fit its constraints.

## Durability

Every task execution in Flyte is automatically persisted. Inputs, outputs, and intermediate results are stored in an object store, giving you:

- **Full observability**: see exactly what data flowed through each step
- **Audit trail**: track what ran, when, and with what parameters
- **Data lineage**: trace outputs back to their inputs

This persistence happens automatically. You don't need to add logging or manually save state. Flyte handles it.

## Reproducibility

Flyte helps you reproduce runs:

- **Caching**: tasks with caching enabled reuse earlier results when inputs match
- **Versioned containers**: code runs in the same environment every time

Caching is configurable per task:

```python
@env.task(cache="auto")
async def expensive_computation(data: str) -> str:
    # This result will be cached and reused for identical inputs
    ...
```

When you rerun a workflow, Flyte serves cached results for unchanged tasks that have caching enabled.

## Recoverability

When something fails, Flyte doesn't make you start over. Failed workflows can resume from where they left off:

- **Completed tasks are preserved**: tasks with caching enabled keep their successful outputs cached
- **Retry from failure point**: no need to re-execute what already succeeded
- **Fine-grained checkpoints**: the `@flyte.trace` decorator creates checkpoints within tasks

This reduces wasted compute and speeds up debugging. When a task fails after hours of prior computation, you fix the issue and continue, not restart.

## Built for scale

Flyte handles the hard parts of distributed execution:

- **Parallel execution**: express parallelism with `asyncio.gather()`, Flyte handles the rest
- **Dynamic workflows**: construct workflows based on runtime data, not just static definitions
{{% variant union %}}- **Fast scheduling**: reusable containers achieve millisecond-level task startup
{{% /variant %}}- **Resource management**: specify CPU, memory, and GPU requirements per task

## What this means in practice

Consider a data pipeline that processes thousands of files, trains a model, and deploys it:

- If file processing fails on item 847, you fix the issue and resume from item 847
- If training succeeds, but deployment fails, you redeploy without retraining
- If you rerun next week with the same data, tasks with caching enabled skip redundant computation
- If you need to audit what happened, every step is recorded

Flyte gives you the flexibility of Python scripts with the reliability of a production system.

## Start here

{{< grid >}}

{{< link-card target="quickstart" icon="123" title="Quickstart" >}}
Install the SDK and run your first workflow locally in a few minutes.
{{< /link-card >}}

{{< link-card target="core-concepts" icon="book" title="Core concepts" >}}
The building blocks of every Flyte program: task environments, tasks, runs, actions, and apps.
{{< /link-card >}}

{{< link-card target="run-modes" icon="play-circle" title="Run modes" >}}
Run the same task code locally in your Python process, or remotely on a devbox or a deployed cluster.
{{< /link-card >}}

{{< link-card target="cheatsheet" icon="card-checklist" title="Cheatsheet" >}}
One-page reference for the most-used Flyte 2 SDK constructs and CLI commands, each linked to its full page.
{{< /link-card >}}

{{< /grid >}}

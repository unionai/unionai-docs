---
title: RetryStrategy
description: "Retry strategy for a task."
icon: braces
version: 2.17.0
variants: +flyte +union
layout: py_api
---

# RetryStrategy

**Package:** `flyte`

Retry strategy for a task.

```python
# Plain count, no pacing.
@env.task(retries=5)
async def call_api(): ...

# Exponential backoff: 10s, 20s, 40s, 80s, capped at 5m.
@env.task(
    retries=flyte.RetryStrategy(
        count=5,
        backoff=flyte.Backoff(
            base=timedelta(seconds=10),
            factor=2.0,
            cap=timedelta(minutes=5),
        ),
    ),
)
async def call_api_with_backoff(): ...

# Retry user failures, an OOM kill or an eviction for exceeding `disk` among them, 3 times,
# and let the platform retry its own failures at most twice.
@env.task(
    resources=flyte.Resources(memory="8Gi", disk="24Gi"),
    retries=flyte.RetryStrategy(count=3, on_system_error=2),
)
async def process(): ...
```


## Parameters

```python
class RetryStrategy(
    count: int,
    backoff: typing.Optional[flyte._retry.Backoff] = None,
    on_system_error: typing.Union[int, ForwardRef('RetryStrategy'), NoneType] = None,
)
```
| Parameter | Type | Description |
|-|-|-|
| `count` | `int` | Number of user retries. `count=0` disables retries. A task that did not fit its resources is retried under this count too: it was OOM killed, exceeded its ephemeral storage (`disk`) limit, or was evicted from a node that ran low on a resource the task was using more of than it requested. |
| `backoff` | `typing.Optional[flyte._retry.Backoff]` | Optional `flyte.Backoff` policy applied between retries. When unset, retries fire immediately back-to-back. |
| `on_system_error` | `typing.Union[int, ForwardRef('RetryStrategy'), NoneType]` | Upper bound on how many times the platform retries a failure it attributes to itself rather than to the task: a lost node, a spot preemption, an infrastructure error. An `int` is the bound; a `RetryStrategy` adds a `backoff` between the retries. It can only lower the platform's own limit, down to `0` for no system retries, never raise it. When unset, the platform default applies. The final attempt of an `interruptible` task never runs on spot capacity, so a low bound moves the task to on-demand capacity sooner, and `on_system_error=0` together with `count=0` means the task never runs on spot. |


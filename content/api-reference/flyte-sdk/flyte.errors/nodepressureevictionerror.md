---
title: NodePressureEvictionError
description: "This error is raised when the underlying task execution fails because its pod was evicted from a node that ran low on memory or disk while the task was using more of that resource than it requested."
icon: exclamation-triangle
version: 2.17.0
variants: +flyte +union
layout: py_api
---

# NodePressureEvictionError

**Package:** `flyte.errors`

This error is raised when the underlying task execution fails because its pod was evicted from a node that ran
low on memory or disk while the task was using more of that resource than it requested.

A task that stays within its requests is not charged for the pressure on its node: that eviction is retried by
the platform as a system failure. To avoid this error, request what the task actually uses, by raising `memory`
or `disk` in the task's `flyte.Resources`.


## Parameters

```python
class NodePressureEvictionError(
    code: str,
    message: str,
    worker: str | None = None,
)
```
| Parameter | Type | Description |
|-|-|-|
| `code` | `str` | |
| `message` | `str` | |
| `worker` | `str \| None` | |


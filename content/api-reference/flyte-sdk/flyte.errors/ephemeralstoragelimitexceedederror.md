---
title: EphemeralStorageLimitExceededError
description: "This error is raised when the underlying task execution fails because the task wrote more to local disk than an ephemeral storage limit allows, so its pod was evicted."
icon: exclamation-triangle
version: 2.17.0
variants: +flyte +union
layout: py_api
---

# EphemeralStorageLimitExceededError

**Package:** `flyte.errors`

This error is raised when the underlying task execution fails because the task wrote more to local disk than
an ephemeral storage limit allows, so its pod was evicted. The error message says which limit was exceeded:

- The limit of the pod or of a container, which is the `disk` value of the task's `flyte.Resources`. Raise
  `disk`, for example with `task.override(resources=flyte.Resources(disk=...))`.
- The size limit of an `emptyDir` volume, which is set on the volume, for example in the task's pod template,
  and does not follow `disk`. Raise that volume's size limit.

Running the task again unchanged fails the same way. Change the limit that was exceeded, or write less to
local disk.


## Parameters

```python
class EphemeralStorageLimitExceededError(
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


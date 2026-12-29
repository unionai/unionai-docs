---
title: SandboxCommandTimedOut
description: "A command exceeded its ``timeout`` and was stopped."
icon: exclamation-triangle
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SandboxCommandTimedOut

**Package:** `flyteplugins.union.sandbox`

A command exceeded its ``timeout`` and was stopped.

Subclass of `SandboxCommandFailed`.


## Parameters

```python
class SandboxCommandTimedOut(
    message: str,
    result: object,
)
```
| Parameter | Type | Description |
|-|-|-|
| `message` | `str` | |
| `result` | `object` | |


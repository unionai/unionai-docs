---
title: SandboxSessionEnded
description: "A call failed because the sandbox ended (for example, it was lost, ran past ``max_duration``, or was aborted)."
icon: exclamation-triangle
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SandboxSessionEnded

**Package:** `flyteplugins.union.sandbox`

A call failed because the sandbox ended (for example, it was lost, ran
past ``max_duration``, or was aborted).

Subclass of `SandboxSessionError`.


## Parameters

```python
class SandboxSessionEnded(
    message: str,
)
```
| Parameter | Type | Description |
|-|-|-|
| `message` | `str` | |


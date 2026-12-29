---
title: SandboxProcessError
description: "A command's stream broke or ended abnormally, or the sandbox has no command with that ``id``."
icon: exclamation-triangle
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SandboxProcessError

**Package:** `flyteplugins.union.sandbox`

A command's stream broke or ended abnormally, or the sandbox has no command with that ``id``.

Subclass of `SandboxSessionError`.


## Parameters

```python
class SandboxProcessError(
    message: str,
)
```
| Parameter | Type | Description |
|-|-|-|
| `message` | `str` | |


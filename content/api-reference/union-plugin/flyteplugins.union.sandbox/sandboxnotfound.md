---
title: SandboxNotFound
description: "No sandbox with that name exists (raised by ``env.connect(..., create=False)``)."
icon: exclamation-triangle
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SandboxNotFound

**Package:** `flyteplugins.union.sandbox`

No sandbox with that name exists (raised by ``env.connect(..., create=False)``).

Subclass of `SandboxSessionError`.


## Parameters

```python
class SandboxNotFound(
    message: str,
)
```
| Parameter | Type | Description |
|-|-|-|
| `message` | `str` | |


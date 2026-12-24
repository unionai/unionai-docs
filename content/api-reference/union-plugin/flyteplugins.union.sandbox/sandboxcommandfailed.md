---
title: SandboxCommandFailed
description: "A command exited with a nonzero status when ``check=True`` (the default)."
icon: exclamation-triangle
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SandboxCommandFailed

**Package:** `flyteplugins.union.sandbox`

A command exited with a nonzero status when ``check=True`` (the default).

``.result`` holds the `CommandResult`
with ``exit_code``, ``stdout``, and ``stderr``.


## Parameters

```python
class SandboxCommandFailed(
    message: str,
    result: object,
)
```
| Parameter | Type | Description |
|-|-|-|
| `message` | `str` | |
| `result` | `object` | |


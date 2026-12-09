---
title: PodSet
description: "`count` pods of a single shape: what a capacity provider is asked to make room for."
icon: braces
version: 2.16.1
variants: +flyte +union
layout: py_api
---

# PodSet

**Package:** `flyteplugins.autoplace`

`count` pods of a single shape: what a capacity provider is asked to make room for.

Quantities are Kubernetes strings (`"4"`, `"500m"`, `"16Gi"`) so the value travels unchanged
from the SDK `Resources` into whatever request the provider files. The accelerator is kept as
the SDK names it (`gpu_type="H100"`, `gpu_class="GPU"`): each provider maps that to its own
node labels, and refuses in `validate` what it cannot provision.


## Parameters

```python
class PodSet(
    count: int,
    cpu: str,
    memory: str,
    gpu_count: int = 0,
    gpu_type: Optional[str] = None,
    gpu_class: Optional[str] = None,
)
```
| Parameter | Type | Description |
|-|-|-|
| `count` | `int` | |
| `cpu` | `str` | |
| `memory` | `str` | |
| `gpu_count` | `int` | |
| `gpu_type` | `Optional[str]` | |
| `gpu_class` | `Optional[str]` | |


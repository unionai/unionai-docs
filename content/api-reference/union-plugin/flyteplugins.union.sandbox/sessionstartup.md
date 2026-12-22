---
title: SessionStartup
description: "Timing breakdown for starting and connecting to a sandbox, in seconds (``sb.startup``)."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SessionStartup

**Package:** `flyteplugins.union.sandbox`

Timing breakdown for starting and connecting to a sandbox, in seconds (``sb.startup``).


## Parameters

```python
class SessionStartup(
    submit: float,
    ready: float,
    connect: float = 0.0,
)
```
| Parameter | Type | Description |
|-|-|-|
| `submit` | `float` | |
| `ready` | `float` | |
| `connect` | `float` | |

## Properties

| Property | Type | Description |
|-|-|-|
| `total` | `float` | Total startup time in seconds (``submit + ready + connect``). |


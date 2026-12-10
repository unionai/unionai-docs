---
title: AutoPlaceSettings
description: "An AutoPlaceEnvironment's placement settings, carried by its tasks as their `plugin_config`."
icon: braces
version: 2.16.1
variants: +flyte +union
layout: py_api
---

# AutoPlaceSettings

**Package:** `flyteplugins.autoplace`

An AutoPlaceEnvironment's placement settings, carried by its tasks as their `plugin_config`.


## Parameters

```python
class AutoPlaceSettings(
    cluster_queues: Tuple[str, ...],
    podsets: Tuple[PodSet, ...],
    search_deadline: timedelta,
    service_account: str,
    provider: CapacityProvider,
)
```
| Parameter | Type | Description |
|-|-|-|
| `cluster_queues` | `Tuple[str, ...]` | |
| `podsets` | `Tuple[PodSet, ...]` | |
| `search_deadline` | `timedelta` | |
| `service_account` | `str` | |
| `provider` | `CapacityProvider` | |


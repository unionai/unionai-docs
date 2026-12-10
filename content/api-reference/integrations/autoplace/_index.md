---
title: Autoplace
description: "Cross-cluster capacity search for flyte (\"AutoPlace\")."
icon: book
version: 2.17.0
variants: +flyte +union
layout: py_api
---

# Autoplace



Cross-cluster capacity search for flyte ("AutoPlace").

`AutoPlaceEnvironment` is a `flyte.TaskEnvironment` whose tasks ask several clusters for capacity at
call time and run on the first cluster that confirms. The orchestration here is cloud-neutral; how a
cloud is asked, and how the placed pod claims the machines, is a `CapacityProvider`. The provider
shipped today is `flyteplugins.autoplace.gke` (GKE Dynamic Workload Scheduler, flex-start).
## Directory

### Classes

| Class | Description |
|-|-|
| [`AutoPlaceEnvironment`](./autoplaceenvironment) | A task environment whose tasks find their own capacity across clusters before they run. |
| [`AutoPlaceSettings`](./autoplacesettings) | An AutoPlaceEnvironment's placement settings, carried by its tasks as their `plugin_config`. |
| [`AutoPlaceTaskTemplate`](./autoplacetasktemplate) | A Python task whose cluster is chosen at call time. |
| [`PodSet`](./podset) | `count` pods of a single shape: what a capacity provider is asked to make room for. |
| [`Reservation`](./reservation) | Capacity reserved in `queue`'s cluster under the provider's handle `name`. |

### Protocols

| Protocol | Description |
|-|-|
| [`CapacityProvider`](./capacityprovider) | What a cloud has to supply for AutoPlace to run on it. |

### Errors

| Exception | Description |
|-|-|
| [`NoCapacityError`](./nocapacityerror) | No candidate cluster reserved the requested capacity, or the task missed the reservation. |

### Methods

| Method | Description |
|-|-|
| [`podset_from_resources()`](#podset_from_resources) | Derive the pod set for `count` pods of `resources` (1 for a plain task, `replicas` for a clustered one). |
| [`register_provider()`](#register_provider) | Make `AutoPlaceEnvironment(provider=name)` build the provider with `factory()`. |
| [`reservation_name()`](#reservation_name) | The handle a search's probe in `queue` reserves under: fixed by the search and the queue, so every queue but the winner's can be released by name without hearing back from its probe, and a retried parent asks again under the same names. |
| [`resolve_provider()`](#resolve_provider) |  |


## Methods

#### podset_from_resources()

```python
def podset_from_resources(
    resources: Resources,
    count: int = 1,
) -> PodSet
```
Derive the pod set for `count` pods of `resources` (1 for a plain task, `replicas` for a
clustered one). Cloud-neutral: the provider decides what it can do with the accelerator.


| Parameter | Type | Description |
|-|-|-|
| `resources` | `Resources` | |
| `count` | `int` | |

#### register_provider()

```python
def register_provider(
    name: str,
    factory: ProviderFactory,
)
```
Make `AutoPlaceEnvironment(provider=name)` build the provider with `factory()`.


| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | |
| `factory` | `ProviderFactory` | |

#### reservation_name()

```python
def reservation_name(
    search: str,
    queue: str,
) -> str
```
The handle a search's probe in `queue` reserves under: fixed by the search and the queue, so every
queue but the winner's can be released by name without hearing back from its probe, and a retried
parent asks again under the same names. A valid Kubernetes object name.


| Parameter | Type | Description |
|-|-|-|
| `search` | `str` | |
| `queue` | `str` | |

#### resolve_provider()

```python
def resolve_provider(
    provider: Union[str, CapacityProvider],
) -> CapacityProvider
```
| Parameter | Type | Description |
|-|-|-|
| `provider` | `Union[str, CapacityProvider]` | |


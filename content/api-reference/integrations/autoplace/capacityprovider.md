---
title: CapacityProvider
description: "What a cloud has to supply for AutoPlace to run on it."
icon: diagram-3
version: 2.17.0
variants: +flyte +union
layout: py_api
---

# CapacityProvider

**Package:** `flyteplugins.autoplace`

What a cloud has to supply for AutoPlace to run on it:

1. `reserve`: ask one queue's cluster for the pod shapes, as a child task submitted to that queue
   (so it runs in the cluster, with its credentials, and a retried parent replays it). It returns
   once the capacity is there and raises otherwise; the search bounds it with `deadline`.
2. `consume`: make the placed task's pods land on the reserved machines: annotations, node
   selectors, tolerations merged into the task's own pod template.
3. `release`: give a reservation back, also a child task in the reservation's cluster. Releasing
   something that was never reserved, or is already gone, must succeed. It must be bounded (a cluster
   that never answers cannot hold up the caller) and should retry, since a failed release is only logged.

`capacity_hold` is how long the cloud keeps reserved machines waiting for pods, which bounds the
placed task's queue time; `max_run` is how long they live, which bounds its deadline.
`environments` are deployed alongside the task environment. `validate` refuses shapes the cloud
cannot provision.


```python
protocol CapacityProvider()
```
## Properties

| Property | Type | Description |
|-|-|-|
| `environments` | `Sequence[TaskEnvironment]` |  |

## Methods

| Method | Description |
|-|-|
| [`consume()`](#consume) |  |
| [`release()`](#release) |  |
| [`reserve()`](#reserve) |  |
| [`validate()`](#validate) |  |


### consume()

```python
def consume(
    pod_template: Optional[PodTemplate],
    reservation: Reservation,
) -> PodTemplate
```
| Parameter | Type | Description |
|-|-|-|
| `pod_template` | `Optional[PodTemplate]` | |
| `reservation` | `Reservation` | |

### release()

```python
def release(
    reservation: Reservation,
    service_account: str,
) -> Awaitable[None]
```
| Parameter | Type | Description |
|-|-|-|
| `reservation` | `Reservation` | |
| `service_account` | `str` | |

### reserve()

```python
def reserve(
    queue: str,
    name: str,
    podsets: Sequence[PodSet],
    deadline: timedelta,
    service_account: str,
) -> Awaitable[Reservation]
```
| Parameter | Type | Description |
|-|-|-|
| `queue` | `str` | |
| `name` | `str` | |
| `podsets` | `Sequence[PodSet]` | |
| `deadline` | `timedelta` | |
| `service_account` | `str` | |

### validate()

```python
def validate(
    podsets: Sequence[PodSet],
)
```
| Parameter | Type | Description |
|-|-|-|
| `podsets` | `Sequence[PodSet]` | |


---
title: SandboxPool
description: "The nodes of one runtime that run the organization's sandboxes in one cluster pool."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SandboxPool

**Package:** `flyteplugins.union.remote`

The nodes of one runtime that run the organization's sandboxes in one cluster pool.

Managing sandbox pools needs Union admin access to the organization.


## Parameters

```python
class SandboxPool(
    pb2: sb.SandboxPoolInfo,
    prewarm: pb.PoolPrewarm | None = None,
)
```
| Parameter | Type | Description |
|-|-|-|
| `pb2` | `sb.SandboxPoolInfo` | |
| `prewarm` | `pb.PoolPrewarm \| None` | |

## Properties

| Property | Type | Description |
|-|-|-|
| `cluster_pool` | `str` |  |
| `concurrency` | `int` | Sessions one node runs at once; 0 for the default. |
| `max_replicas` | `int` | The most nodes the pool runs; 0 for the default. |
| `organization` | `str` |  |
| `reasons` | `list[pb.PoolShortfall]` | Why fewer than ``replicas`` warm nodes are running; empty when they all are. |
| `replicas` | `int` | Nodes kept warm with nothing queued. |
| `running` | `int` |  |
| `runtime` | `str` |  |
| `starting` | `int` |  |
| `template_volume` | `str` | The name of the volume the pool's session disks are copied from (not the artifact's name). |
| `updated_at` | `datetime \| None` |  |

## Methods

| Method | Description |
|-|-|
| [`create()`](#create) | Run the organization's ``runtime`` sandboxes in ``cluster_pool``. |
| [`delete()`](#delete) | Delete the sandbox pool of ``runtime`` in ``cluster_pool``: its nodes drain once idle. |
| [`get()`](#get) | The sandbox pool of ``runtime`` in ``cluster_pool``. |
| [`listall()`](#listall) | The organization's sandbox pools, only those of ``runtime`` if given. |
| [`to_dict()`](#to_dict) | Convert the object to a JSON-serializable dictionary. |
| [`to_json()`](#to_json) | Convert the object to a JSON string. |
| [`update()`](#update) | Change a sandbox pool. |


### create()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await SandboxPool.create.aio()`.
```python
def create(
    cls,
    cluster_pool: str,
    template: str,
    runtime: str = 'microvm',
    concurrency: int | None = None,
    max_replicas: int | None = None,
    replicas: int | None = None,
    project: str | None = None,
    domain: str | None = None,
) -> SandboxPool
```
Run the organization's ``runtime`` sandboxes in ``cluster_pool``.



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `cluster_pool` | `str` | The cluster pool whose clusters run the pool's nodes. It needs an active queue. |
| `template` | `str` | The template session disks are copied from, ``name`` (its latest version) or ``name:version``: an artifact `create_sandbox_template` published. |
| `runtime` | `str` | ``microvm`` (default) or ``gvisor``. |
| `concurrency` | `int \| None` | Sessions one node runs at once. Default: the platform's. |
| `max_replicas` | `int \| None` | The most nodes the pool runs. Default: the platform's. |
| `replicas` | `int \| None` | Nodes to keep warm with nothing queued. Default: none. |
| `project` | `str \| None` | The template's project. Default: the one Flyte was initialized with. |
| `domain` | `str \| None` | The template's domain. Default: the one Flyte was initialized with. |

**Raises**

| Exception | Description |
|-|-|
| `SandboxPoolExistsError` | The cluster pool already has a sandbox pool of this runtime; change it with `update`. |

### delete()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await SandboxPool.delete.aio()`.
```python
def delete(
    cls,
    cluster_pool: str,
    runtime: str = 'microvm',
)
```
Delete the sandbox pool of ``runtime`` in ``cluster_pool``: its nodes drain once idle.



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `cluster_pool` | `str` | |
| `runtime` | `str` | |

**Raises**

| Exception | Description |
|-|-|
| `SandboxPoolNotFoundError` | The cluster pool has no sandbox pool of this runtime. |

### get()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await SandboxPool.get.aio()`.
```python
def get(
    cls,
    cluster_pool: str,
    runtime: str = 'microvm',
) -> SandboxPool
```
The sandbox pool of ``runtime`` in ``cluster_pool``.



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `cluster_pool` | `str` | |
| `runtime` | `str` | |

**Raises**

| Exception | Description |
|-|-|
| `SandboxPoolNotFoundError` | The cluster pool has no sandbox pool of this runtime. |

### listall()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await SandboxPool.listall.aio()`.
```python
def listall(
    cls,
    runtime: str | None = None,
) -> AsyncIterator[SandboxPool]
```
The organization's sandbox pools, only those of ``runtime`` if given.


| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `runtime` | `str \| None` | |

### to_dict()

```python
def to_dict()
```
Convert the object to a JSON-serializable dictionary.



**Returns:** dict: A dictionary representation of the object.

### to_json()

```python
def to_json()
```
Convert the object to a JSON string.



**Returns:** str: A JSON string representation of the object.

### update()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await SandboxPool.update.aio()`.
```python
def update(
    cls,
    cluster_pool: str,
    template: str | None = None,
    runtime: str = 'microvm',
    concurrency: int | None = None,
    max_replicas: int | None = None,
    replicas: int | None = None,
    project: str | None = None,
    domain: str | None = None,
) -> SandboxPool
```
Change a sandbox pool. ``concurrency``, ``max_replicas`` and ``replicas`` not passed keep their
current values (``replicas=0`` keeps no nodes warm).

``template`` moves the pool to a template (``name`` for its latest version); without it the pool
keeps its template. Either way the pool's nodes move to the platform's current node version.



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `cluster_pool` | `str` | |
| `template` | `str \| None` | |
| `runtime` | `str` | |
| `concurrency` | `int \| None` | |
| `max_replicas` | `int \| None` | |
| `replicas` | `int \| None` | |
| `project` | `str \| None` | |
| `domain` | `str \| None` | |

**Raises**

| Exception | Description |
|-|-|
| `SandboxPoolNotFoundError` | The cluster pool has no sandbox pool of this runtime. |


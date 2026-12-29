---
title: SnapshotFuture
description: "Handle for an in-progress snapshot from ``sb.snapshot(wait=False)`` or ``sb.suspend(wait=False)``."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SnapshotFuture

**Package:** `flyteplugins.union.sandbox`

Handle for an in-progress snapshot from ``sb.snapshot(wait=False)`` or ``sb.suspend(wait=False)``.

The captured state is already fixed when this object is returned. Call
``await fut.wait()`` to get the committed `SandboxSnapshot`. You can
also pass ``fut`` directly to ``env.session(name, snapshot=fut)``: for a
suspended sandbox resumed in place on the same ``SandboxEnvironment``, this
resumes without waiting for the commit to finish.


## Parameters

```python
class SnapshotFuture(
    session: str,
    paused_ms: int,
    generation: int,
    committed: Awaitable[SandboxSnapshot],
)
```
| Parameter | Type | Description |
|-|-|-|
| `session` | `str` | |
| `paused_ms` | `int` | |
| `generation` | `int` | |
| `committed` | `Awaitable[SandboxSnapshot]` | |

## Methods

| Method | Description |
|-|-|
| [`done()`](#done) | Return ``True`` if the snapshot commit has finished (succeeded or failed). |
| [`wait()`](#wait) | Wait for the snapshot commit to finish and return the `SandboxSnapshot`. |


### done()

```python
def done()
```
Return ``True`` if the snapshot commit has finished (succeeded or failed).


### wait()

```python
def wait()
```
Wait for the snapshot commit to finish and return the `SandboxSnapshot`.

Raises if the commit failed. Safe to await more than once.



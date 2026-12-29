---
title: SandboxBaseDisk
description: "Base disk recorded when a sandbox was created."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# SandboxBaseDisk

**Package:** `flyteplugins.union.remote`

Base disk recorded when a sandbox was created.

Holds the committed disk's ``uri`` (volume locator) and, if it was
published as an artifact, its ``artifact`` name and ``artifact_version``.


## Parameters

```python
class SandboxBaseDisk(
    uri: str,
    artifact: str = '',
    artifact_version: str = '',
)
```
| Parameter | Type | Description |
|-|-|-|
| `uri` | `str` | |
| `artifact` | `str` | |
| `artifact_version` | `str` | |

## Methods

| Method | Description |
|-|-|
| [`describe()`](#describe) | Return ``"artifact:version"`` when published as an artifact, otherwise ``uri``. |
| [`to_pb()`](#to_pb) |  |


### describe()

```python
def describe()
```
Return ``"artifact:version"`` when published as an artifact, otherwise ``uri``.


### to_pb()

```python
def to_pb()
```

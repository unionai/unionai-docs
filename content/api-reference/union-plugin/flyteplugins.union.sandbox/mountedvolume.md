---
title: MountedVolume
description: "A block volume mounted in a running sandbox (``sb.mounts[path]``)."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# MountedVolume

**Package:** `flyteplugins.union.sandbox`

A block volume mounted in a running sandbox (``sb.mounts[path]``).

Each mount is a private copy of `volume` at `path`. Writes to a
read-write mount are discarded when the sandbox closes, is cancelled, or
fails unless you call `commit`. For untrusted code, mount volumes
read-only.


## Parameters

```python
class MountedVolume(
    sb: 'Sandbox',
    path: str,
    volume: ROBlockVolume,
    mode: MountMode,
)
```
| Parameter | Type | Description |
|-|-|-|
| `sb` | `'Sandbox'` | |
| `path` | `str` | |
| `volume` | `ROBlockVolume` | |
| `mode` | `MountMode` | |

## Methods

| Method | Description |
|-|-|
| [`commit()`](#commit) | Commit this mount's current state and return it as a new `ROBlockVolume`. |


### commit()

```python
def commit()
```
Commit this mount's current state and return it as a new `ROBlockVolume`.

The sandbox keeps running; writes to this mount pause briefly during the
commit. The sandbox's own disk is not committed (use
`Sandbox.commit`).

Raises `SandboxUsageError` if the volume is mounted read-only.
A committed volume holds a filesystem written by code in the sandbox; do
not mount volumes written by untrusted code in trusted environments.



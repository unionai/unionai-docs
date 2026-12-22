---
title: Mount
description: "A block volume mounted in a sandbox: ``mounts={\"/data\": Mount(vol, mode=\"rw\")}``."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# Mount

**Package:** `flyteplugins.union.sandbox`

A block volume mounted in a sandbox: ``mounts={"/data": Mount(vol, mode="rw")}``.

``mode="ro"`` (the default) mounts the volume read-only. ``mode="rw"``
mounts it read-write so changes stay in the sandbox's private copy until
committed with ``await sb.mounts[path].commit()``. Passing a bare
`ROBlockVolume` in ``mounts=`` is equivalent to ``Mount(vol)``.

Each mounted volume is a private copy of the version named, which is never
changed. What the session writes to a read-write one is kept only by
``sb.mounts[path].commit()``: a session that closes, is cancelled or fails
drops what it wrote since. A volume committed from a sandbox holds an ext4
filesystem its code wrote, which the kernel of whatever mounts it next reads:
for code you don't trust, mount volumes read-only, or none.


## Parameters

```python
class Mount(
    volume: ROBlockVolume,
    mode: MountMode = 'ro',
)
```
| Parameter | Type | Description |
|-|-|-|
| `volume` | `ROBlockVolume` | |
| `mode` | `MountMode` | |


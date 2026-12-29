---
title: FileEntry
description: "Metadata for a single entry returned by `FileSystem.ls` or `FileSystem.stat`."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# FileEntry

**Package:** `flyteplugins.union.sandbox`

Metadata for a single entry returned by `FileSystem.ls` or `FileSystem.stat`.


## Parameters

```python
class FileEntry(
    name: str,
    path: str,
    type: FileType,
    size: int,
    mode: int,
    modified_at: datetime,
)
```
| Parameter | Type | Description |
|-|-|-|
| `name` | `str` | |
| `path` | `str` | |
| `type` | `FileType` | |
| `size` | `int` | |
| `mode` | `int` | |
| `modified_at` | `datetime` | |

## Properties

| Property | Type | Description |
|-|-|-|
| `is_dir` | `bool` | ``True`` if this entry is a directory. |


---
title: StorageOptions
description: "What a library needs to reach a store the way Flyte does."
icon: braces
version: 2.17.3
variants: +flyte +union
layout: py_api
---

# StorageOptions

**Package:** `flyte.storage`

What a library needs to reach a store the way Flyte does. See `flyte.storage.get_storage_options`.



## Parameters

```python
class StorageOptions(
    options: typing.Dict[str, str] = <factory>,
    expires_at: datetime.datetime | None = None,
)
```
| Parameter | Type | Description |
|-|-|-|
| `options` | `typing.Dict[str, str]` | Settings under the names of the Rust `object_store` crate, such as `endpoint` or `access_key_id`. They can hold secrets, so they are left out of the repr. Empty when the store is a local path, or when the environment says all there is to say (a workload identity, say). |
| `expires_at` | `datetime.datetime \| None` | When the credentials in `options` stop working, or None if they don't. |


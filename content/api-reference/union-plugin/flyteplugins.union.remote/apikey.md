---
title: ApiKey
description: "Represents a Union API Key (OAuth Application)."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# ApiKey

**Package:** `flyteplugins.union.remote`

Represents a Union API Key (OAuth Application).

API Keys in Union are OAuth 2.0 applications that can be used for
headless authentication. They support client credentials flow for
machine-to-machine authentication.



## Parameters

```python
class ApiKey(
    pb2: App,
    organization: str | None = None,
    encoded_credentials: str | None = None,
)
```
| Parameter | Type | Description |
|-|-|-|
| `pb2` | `App` | The underlying protobuf App message |
| `organization` | `str \| None` | The organization this API key belongs to (for serverless) |
| `encoded_credentials` | `str \| None` | Base64-encoded credentials for UNION_API_KEY env var |

## Properties

| Property | Type | Description |
|-|-|-|
| `client_id` | `str` | The OAuth client ID. |
| `client_name` | `str` | The human-readable name of the API key. |
| `client_secret` | `str` | The OAuth client secret (only available on creation or rotation). |
| `display_name` | `str` | The name to show for the key: its human-readable name, or the client ID if it has none.  With the Zitadel identity provider the client ID is a generated numeric ID, so the name is the only way to tell keys apart. |

## Methods

| Method | Description |
|-|-|
| [`create()`](#create) | Create a new API key. |
| [`delete()`](#delete) | Delete an API key. |
| [`get()`](#get) | Get an API key by client ID. |
| [`listall()`](#listall) | List all API keys. |
| [`rotate()`](#rotate) | Issue a new secret for an existing API key. |
| [`to_dict()`](#to_dict) | Convert the object to a JSON-serializable dictionary. |
| [`to_json()`](#to_json) | Convert the object to a JSON string. |
| [`update()`](#update) | Update an API key. |


### create()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await ApiKey.create.aio()`.
```python
def create(
    cls,
    name: str,
    redirect_uris: list[str] | None = None,
    skip_default_policy_assignments: bool = False,
) -> ApiKey
```
Create a new API key.



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `name` | `str` | Human-readable name for the API key |
| `redirect_uris` | `list[str] \| None` | OAuth redirect URIs (defaults to localhost callback) |
| `skip_default_policy_assignments` | `bool` | If True, the server will not attach its default policies to the new app. The caller is responsible for granting access via ``flyte create assignment``. |

**Returns**

ApiKey instance with client_secret populated


**Raises**

| Exception | Description |
|-|-|
| `Exception` | If API key creation fails |

### delete()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await ApiKey.delete.aio()`.
```python
def delete(
    cls,
    client_id: str,
)
```
Delete an API key.



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `client_id` | `str` | The OAuth client ID to delete |

**Raises**

| Exception | Description |
|-|-|
| `Exception` | If deletion fails |

### get()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await ApiKey.get.aio()`.
```python
def get(
    cls,
    client_id: str,
) -> ApiKey
```
Get an API key by client ID.



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `client_id` | `str` | The OAuth client ID |

**Returns**

ApiKey instance


**Raises**

| Exception | Description |
|-|-|
| `Exception` | If API key not found |

### listall()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await ApiKey.listall.aio()`.
```python
def listall(
    cls,
    limit: int = 100,
) -> AsyncIterator[ApiKey]
```
List all API keys.

**Yields:**

ApiKey instances



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `limit` | `int` | Maximum number of keys to return |

### rotate()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await ApiKey.rotate.aio()`.
```python
def rotate(
    cls,
    client_id: str,
) -> ApiKey
```
Issue a new secret for an existing API key. Only keys on Zitadel can be rotated.

Anything that uses the old secret (CI secrets, ``FLYTE_API_KEY`` in a
deployment) has to be updated with the new one. An old secret used in
the last 10 minutes can keep working for up to 10 minutes after
rotation, so rotation is not an instant revocation. The client ID, name
and policy assignments stay the same.



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `client_id` | `str` | The key's client ID or its name |

**Returns**

ApiKey instance with client_secret and encoded_credentials populated


**Raises**

| Exception | Description |
|-|-|
| `RuntimeError` | If the key isn't on Zitadel (checked before anything is changed), or if Update returns no secret. In that case the outcome is unknown: the old secret may already have been replaced. |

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
> `result = await ApiKey.update.aio()`.
```python
def update(
    cls,
    client_id: str,
    client_name: str | None = None,
    redirect_uris: list[str] | None = None,
) -> ApiKey
```
Update an API key.



| Parameter | Type | Description |
|-|-|-|
| `cls` |  | |
| `client_id` | `str` | The OAuth client ID to update |
| `client_name` | `str \| None` | New name for the API key |
| `redirect_uris` | `list[str] \| None` | New redirect URIs |

**Returns**

Updated ApiKey instance


**Raises**

| Exception | Description |
|-|-|
| `Exception` | If update fails |


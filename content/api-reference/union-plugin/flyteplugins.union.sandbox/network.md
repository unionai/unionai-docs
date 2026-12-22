---
title: Network
description: "Outbound network policy for a sandbox."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# Network

**Package:** `flyteplugins.union.sandbox`

Outbound network policy for a sandbox. Default: none (loopback only).

Enforced outside the sandbox on TCP and UDP traffic. Private network ranges
(cluster pods, services, and nodes) are blocked unless ``allow_cidrs``
includes them. Link-local addresses (cloud metadata) and loopback are
always blocked. TLS stays end-to-end.


## Parameters

```python
class Network(
    open: bool = False,
    allow_domains: Tuple[str, ...] = (),
    allow_cidrs: Tuple[str, ...] = (),
)
```
| Parameter | Type | Description |
|-|-|-|
| `open` | `bool` | |
| `allow_domains` | `Tuple[str, ...]` | |
| `allow_cidrs` | `Tuple[str, ...]` | |

## Methods

| Method | Description |
|-|-|
| [`allow()`](#allow) | Allow outbound traffic only to the given ``domains`` and ``cidrs``. |
| [`blocked()`](#blocked) | No outbound network (the default). |
| [`internet()`](#internet) | Allow all outbound internet traffic (private and link-local ranges remain blocked). |
| [`pypi()`](#pypi) | Allow outbound traffic to PyPI only, for ``pip install``. |


### allow()

```python
def allow(
    *domains: str,
    cidrs: Union[str, Sequence[str]] = (),
) -> Network
```
Allow outbound traffic only to the given ``domains`` and ``cidrs``.


| Parameter | Type | Description |
|-|-|-|
| `*domains` | `str` | |
| `cidrs` | `Union[str, Sequence[str]]` | |

### blocked()

```python
def blocked()
```
No outbound network (the default).


### internet()

```python
def internet()
```
Allow all outbound internet traffic (private and link-local ranges remain blocked).


### pypi()

```python
def pypi()
```
Allow outbound traffic to PyPI only, for ``pip install``.



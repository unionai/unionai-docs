---
title: Tty
description: "Terminal configuration for `Sandbox.start` (``tty=Tty(rows, cols)``)."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# Tty

**Package:** `flyteplugins.union.sandbox`

Terminal configuration for `Sandbox.start` (``tty=Tty(rows, cols)``).

Attaches a pseudo-terminal to stdin, stdout, and stderr so shells show
prompts and job control, interactive tools use color and cursor controls,
and ``p.stdin.write(b"\x03")`` sends Ctrl-C. Output is merged into
``p.stdout``.


## Parameters

```python
class Tty(
    rows: int = 24,
    cols: int = 80,
    term: str = '',
)
```
| Parameter | Type | Description |
|-|-|-|
| `rows` | `int` | |
| `cols` | `int` | |
| `term` | `str` | |


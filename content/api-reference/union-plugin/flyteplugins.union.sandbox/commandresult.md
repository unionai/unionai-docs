---
title: CommandResult
description: "Result of a finished command from `Sandbox.run` or `Process.wait`."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# CommandResult

**Package:** `flyteplugins.union.sandbox`

Result of a finished command from `Sandbox.run` or `Process.wait`.


## Parameters

```python
class CommandResult(
    command: str,
    exit_code: int,
    stdout: str,
    stderr: str,
    duration: float,
    reason: str = '',
    timed_out: bool = False,
    truncated: bool = False,
)
```
| Parameter | Type | Description |
|-|-|-|
| `command` | `str` | |
| `exit_code` | `int` | |
| `stdout` | `str` | |
| `stderr` | `str` | |
| `duration` | `float` | |
| `reason` | `str` | |
| `timed_out` | `bool` | |
| `truncated` | `bool` | |

## Properties

| Property | Type | Description |
|-|-|-|
| `ok` | `bool` | ``True`` if ``exit_code == 0``. |


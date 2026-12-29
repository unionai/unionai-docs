---
title: Process
description: "A running command returned by `Sandbox.start` or `Sandbox.process`."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# Process

**Package:** `flyteplugins.union.sandbox`

A running command returned by `Sandbox.start` or `Sandbox.process`.

Stream lines with ``async for line in p.stdout`` (or ``p.stderr``) as
``bytes``, or stream raw chunks with ``async for chunk in p.stdout.chunks()``.
Call ``await p.wait()`` to wait for exit and obtain a `CommandResult`
(retaining up to 64 MiB of the tail per stream).

Commands started with ``stdin=True`` or ``tty=`` support writing via
`stdin`; terminal commands support `resize`; any started command
supports `signal`.


## Parameters

```python
class Process(
    command: str = '',
    timeout: Optional[float] = None,
    hint: str = '',
)
```
| Parameter | Type | Description |
|-|-|-|
| `command` | `str` | |
| `timeout` | `Optional[float]` | |
| `hint` | `str` | |

## Properties

| Property | Type | Description |
|-|-|-|
| `id` | `str` | Command identifier inside the sandbox, used by `Sandbox.process` to reattach. |
| `stdin` | `Input` | Writable stdin handle for commands started with ``stdin=True`` or ``tty=``.  Use ``async with p.stdin as stdin:`` to close stdin (EOF) when the block exits:  `p = await sb.start("python3 -", stdin=True) async with p.stdin as stdin: await stdin.write("print(6 * 7)\n") print((await p.wait()).stdout)`  Call ``await p.stdin.write(...)`` directly to send input without closing stdin (for example, typing into an interactive shell). Raises `SandboxUsageError` if the command has no stdin. |

## Methods

| Method | Description |
|-|-|
| [`resize()`](#resize) | Resize the command's terminal to ``rows`` by ``cols`` (each 1 to 65535). |
| [`signal()`](#signal) | Send POSIX ``signal`` (for example ``signal.SIGINT`` or ``signal.SIGTERM``) to the command and its children. |
| [`wait()`](#wait) | Wait for the command to exit and return its `CommandResult`. |


### resize()

```python
def resize(
    rows: int,
    cols: int,
)
```
Resize the command's terminal to ``rows`` by ``cols`` (each 1 to 65535).

Raises `SandboxUsageError` if the command was not started with ``tty=``.


| Parameter | Type | Description |
|-|-|-|
| `rows` | `int` | |
| `cols` | `int` | |

### signal()

```python
def signal(
    signal: int,
)
```
Send POSIX ``signal`` (for example ``signal.SIGINT`` or ``signal.SIGTERM``) to the command and its children.

Repeatable signals (``SIGHUP``, ``SIGKILL``, ``SIGTERM``, ``SIGCONT``,
``SIGSTOP``) are retried on transient connection errors; other signals
are sent once.


| Parameter | Type | Description |
|-|-|-|
| `signal` | `int` | |

### wait()

```python
def wait(
    check: bool = True,
) -> CommandResult
```
Wait for the command to exit and return its `CommandResult`.

With ``check=True`` (default), a nonzero exit raises
`SandboxCommandFailed` and exceeding ``timeout`` raises
`SandboxCommandTimedOut` (both carry ``.result``). If the
command's stream breaks, raises `SandboxProcessError` (or
`SandboxSessionEnded` if the sandbox ended).


| Parameter | Type | Description |
|-|-|-|
| `check` | `bool` | |


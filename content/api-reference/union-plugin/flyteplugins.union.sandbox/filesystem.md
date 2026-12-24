---
title: FileSystem
description: "File operations inside a sandbox (``sb.fs``)."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# FileSystem

**Package:** `flyteplugins.union.sandbox`

File operations inside a sandbox (``sb.fs``).

Relative paths resolve under ``/work``. Refused calls raise standard Python
file errors (``FileNotFoundError``, ``PermissionError``,
``FileExistsError``, or ``OSError``). Failures to reach the sandbox raise
`SandboxSessionError` or `SandboxSessionEnded`.


## Parameters

```python
class FileSystem(
    client: Callable[[], Awaitable[SandboxClient]],
    explain: Callable[[BaseException], Awaitable[BaseException]],
)
```
| Parameter | Type | Description |
|-|-|-|
| `client` | `Callable[[], Awaitable[SandboxClient]]` | |
| `explain` | `Callable[[BaseException], Awaitable[BaseException]]` | |

## Methods

| Method | Description |
|-|-|
| [`download()`](#download) | Copy sandbox file ``src`` to local path ``dst`` (creating local parents) and return ``Path(dst)``. |
| [`download_dir()`](#download_dir) | Copy sandbox directory ``src`` to local directory ``dst`` concurrently and return ``Path(dst)``. |
| [`exists()`](#exists) | Return ``True`` if ``path`` exists in the sandbox, ``False`` otherwise. |
| [`ls()`](#ls) | List entries in ``path`` (default ``/work``), sorted by name; non-recursive. |
| [`mkdir()`](#mkdir) | Create directory ``path`` and any missing parents (like ``mkdir -p``). |
| [`read_bytes()`](#read_bytes) | Read and return the bytes at ``path``. |
| [`read_text()`](#read_text) | Read ``path`` as UTF-8 text. |
| [`rm()`](#rm) | Remove a file, symlink, or empty directory. |
| [`stat()`](#stat) | Return a `FileEntry` for ``path``. |
| [`upload()`](#upload) | Copy local file ``src`` to ``dst`` in the sandbox. |
| [`upload_dir()`](#upload_dir) | Copy local directory ``src`` under ``dst`` in the sandbox, uploading files concurrently. |
| [`write_bytes()`](#write_bytes) | Write ``data`` to ``path``, overwriting any existing file and creating missing parent directories. |
| [`write_text()`](#write_text) | Write UTF-8 ``text`` to ``path``, overwriting any existing file and creating missing parent directories. |


### download()

```python
def download(
    src: str,
    dst: str | os.PathLike,
) -> Path
```
Copy sandbox file ``src`` to local path ``dst`` (creating local parents) and return ``Path(dst)``.


| Parameter | Type | Description |
|-|-|-|
| `src` | `str` | |
| `dst` | `str \| os.PathLike` | |

### download_dir()

```python
def download_dir(
    src: str,
    dst: str | os.PathLike,
) -> Path
```
Copy sandbox directory ``src`` to local directory ``dst`` concurrently and return ``Path(dst)``.

Only plain file names inside ``dst`` are written.


| Parameter | Type | Description |
|-|-|-|
| `src` | `str` | |
| `dst` | `str \| os.PathLike` | |

### exists()

```python
def exists(
    path: str,
) -> bool
```
Return ``True`` if ``path`` exists in the sandbox, ``False`` otherwise.


| Parameter | Type | Description |
|-|-|-|
| `path` | `str` | |

### ls()

```python
def ls(
    path: str = '.',
) -> list[FileEntry]
```
List entries in ``path`` (default ``/work``), sorted by name; non-recursive.


| Parameter | Type | Description |
|-|-|-|
| `path` | `str` | |

### mkdir()

```python
def mkdir(
    path: str,
    mode: int = 493,
)
```
Create directory ``path`` and any missing parents (like ``mkdir -p``).

Does nothing if ``path`` is already a directory; an existing directory
keeps its mode.


| Parameter | Type | Description |
|-|-|-|
| `path` | `str` | |
| `mode` | `int` | |

### read_bytes()

```python
def read_bytes(
    path: str,
) -> bytes
```
Read and return the bytes at ``path``. Raises ``FileNotFoundError`` if missing.


| Parameter | Type | Description |
|-|-|-|
| `path` | `str` | |

### read_text()

```python
def read_text(
    path: str,
) -> str
```
Read ``path`` as UTF-8 text. Raises ``FileNotFoundError`` if missing.


| Parameter | Type | Description |
|-|-|-|
| `path` | `str` | |

### rm()

```python
def rm(
    path: str,
    recursive: bool = False,
    missing_ok: bool = False,
)
```
Remove a file, symlink, or empty directory.

Pass ``recursive=True`` to remove a directory and its contents. Pass
``missing_ok=True`` to ignore a missing ``path``.


| Parameter | Type | Description |
|-|-|-|
| `path` | `str` | |
| `recursive` | `bool` | |
| `missing_ok` | `bool` | |

### stat()

```python
def stat(
    path: str,
) -> FileEntry
```
Return a `FileEntry` for ``path``. Raises ``FileNotFoundError`` if missing.


| Parameter | Type | Description |
|-|-|-|
| `path` | `str` | |

### upload()

```python
def upload(
    src: str | os.PathLike,
    dst: str,
)
```
Copy local file ``src`` to ``dst`` in the sandbox.

Files larger than 512 MiB raise `SandboxUsageError` (also a
``ValueError``) before being read.


| Parameter | Type | Description |
|-|-|-|
| `src` | `str \| os.PathLike` | |
| `dst` | `str` | |

### upload_dir()

```python
def upload_dir(
    src: str | os.PathLike,
    dst: str,
)
```
Copy local directory ``src`` under ``dst`` in the sandbox, uploading files concurrently.

Raises ``FileNotFoundError`` or ``NotADirectoryError`` if ``src`` is
missing or not a directory. For trees with thousands of files, upload an
archive and unpack it with `Sandbox.run` instead.


| Parameter | Type | Description |
|-|-|-|
| `src` | `str \| os.PathLike` | |
| `dst` | `str` | |

### write_bytes()

```python
def write_bytes(
    path: str,
    data: bytes,
    mode: int = 420,
)
```
Write ``data`` to ``path``, overwriting any existing file and creating missing parent directories.

At most 512 MiB per file; larger payloads raise `SandboxUsageError`
(also a ``ValueError``) before anything is sent.


| Parameter | Type | Description |
|-|-|-|
| `path` | `str` | |
| `data` | `bytes` | |
| `mode` | `int` | |

### write_text()

```python
def write_text(
    path: str,
    text: str,
    mode: int = 420,
)
```
Write UTF-8 ``text`` to ``path``, overwriting any existing file and creating missing parent directories.


| Parameter | Type | Description |
|-|-|-|
| `path` | `str` | |
| `text` | `str` | |
| `mode` | `int` | |


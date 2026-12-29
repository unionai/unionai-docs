---
title: ConnectPhase
description: "Progress event passed to the ``on_phase`` callback of `SandboxEnvironment.connect`."
icon: braces
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# ConnectPhase

**Package:** `flyteplugins.union.sandbox`

Progress event passed to the ``on_phase`` callback of `SandboxEnvironment.connect`.

``step`` is one of:

- ``"finding"``: looking up the sandbox, or creating it if missing;
- ``"waiting"``: waiting for the sandbox to start (check `placed` to
  distinguish queued from starting);
- ``"restoring"``: starting a new run (``generation``) after the previous
  run ended;
- ``"connecting"``: sandbox is ready; resuming if suspended and checking
  connectivity;
- ``"resumed"``: resumed a suspended sandbox;
- ``"ending"``: waiting for an expired suspended sandbox to finish ending
  before restoring it;
- ``"retrying"``: sandbox did not answer (``message`` explains why) and is
  being retried;
- ``"deleted"``: deleted a newly created sandbox after giving up
  (``message`` explains why); ``"delete_failed"`` if cleanup failed.


## Parameters

```python
class ConnectPhase(
    step: ConnectStep,
    sandbox: str,
    state: str = '',
    phase: str = '',
    generation: int = 0,
    queue: Optional[str] = None,
    message: str = '',
)
```
| Parameter | Type | Description |
|-|-|-|
| `step` | `ConnectStep` | |
| `sandbox` | `str` | |
| `state` | `str` | |
| `phase` | `str` | |
| `generation` | `int` | |
| `queue` | `Optional[str]` | |
| `message` | `str` | |

## Properties

| Property | Type | Description |
|-|-|-|
| `placed` | `bool` | ``True`` once the sandbox has been placed and started (it may still be booting). |


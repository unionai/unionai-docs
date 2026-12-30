---
title: Fork a run
description: Replay a run, finished or still running, with new code or new inputs on any action, reusing what still holds.
icon: signpost-split
weight: 16
variants: -flyte +union
mermaid: true
---

# Fork a run

Forking replays a prior run with the code and inputs you have **now**: the actions that succeeded
are reused, and the ones you changed re-execute. Go back to a run, change a task's code or any
action's inputs, and re-run only what that change affects. The source run can be finished or still
running, so you can also branch a run while it's going and compare the two as they roll out.

```bash
flyte fork <run-name> main.py main
```

A fresh code bundle is built from your working tree, so nothing about the source run's code is
replayed except where it is unchanged.

Use a fork to:

- **Fix a bug and keep the work.** Fix the failing task and fork: everything upstream of it is reused.
- **Debug a run while it's live.** Spot a wrong step mid-run, change it, and fork without stopping
  the original.
- **Ask "what if?".** Change one action's inputs or one task's code and compare the fork with the
  source: what if the agent had made a different tool call, what if a tool had returned something
  else, what if training used a different reward from step 4 on.

> [!NOTE] Availability
> `flyte fork` ships in `flyteplugins-union` 0.8.1 and later (`pip install flyteplugins-union`),
> alongside `flyte` 2.6.5. It is remote-only: forking a run has no local equivalent.
> `--task-action-inputs` and `--target-action` require `flyteplugins-union` 0.21.1 or later and
> `flyte` 2.13.4 or later where you fork. The image of every task in the run needs `flyte` 2.13.4
> or later; it doesn't need `flyteplugins-union`. Forking a run that is still running needs
> `flyteplugins-union` 0.24.0 or later.

## How it relates to rerun and recover

[Recovery](./recover-runs) deliberately refuses to substitute your code, because it exists to
survive infrastructure failures rather than to patch a run. Fork is the verb that does substitute
it, and the three form a progression:

| Command | Code | Actions |
|---|---|---|
| `flyte rerun <run>` | the source run's | everything re-executes |
| `flyte rerun <run> --recover` | the source run's | succeeded actions reused |
| `flyte fork <run> <file> <task>` | **yours** | succeeded actions reused |

```mermaid
flowchart LR
    R["Source run<br/>(failed or running)"] -- "same code<br/>everything re-runs" --> A["flyte rerun"]
    R -- "same code<br/>reuse succeeded" --> B["flyte rerun --recover"]
    R -- "reuse succeeded" --> C["flyte fork"]
    L["Your working tree<br/>or the console editor"] -- "new code, new inputs" --> C
```

## Fork from the console

Every task action in a run's action tree has **Edit inputs** and **Edit code** in its menu. Make
any number of edits, then click **Fork** at the top of the page, which replaces **Rerun** once
anything is edited.

![The action menu of a call_tool action, with Edit inputs and Edit code](../../../_static/images/user-guide/task-deployment/fork-runs/edit-inputs-menu.png)

**Edit inputs** opens the action's inputs, prefilled with the values it received in the source
run. Edited actions are marked **Edited** in the tree, and the editor lists what changed.

![The Edit call_tool inputs panel, with query changed to checkout errors region=eu-west](../../../_static/images/user-guide/task-deployment/fork-runs/edit-action-inputs.png)

**Edit code** opens the action's code in the **Code** tab, at its function. A fork changes the code
of one action: that action and the tasks it calls run the edited code, and every other action keeps
the source run's code. Edit the root action to change the code of the whole run.

![The Code tab editing the think task for a fork, with one line changed](../../../_static/images/user-guide/task-deployment/fork-runs/edit-code.png)

**Fork** opens the launch drawer on your edits, where you can review them and set the run's
context, settings, environment variables and labels before launching. The new run carries a
**Fork** badge, and actions reused from the source show as recovered.

## Change the inputs of an action inside a run

The same edits are available from the CLI and the SDK: see
[Changing the inputs of actions inside the run](#changing-the-inputs-of-actions-inside-the-run) and
[Changing one action's code](#changing-one-actions-code).

## Fork a run that's still running

When the source is still running, the fork reuses whatever the source has succeeded by the time
the fork needs it, and runs fresh anything still in flight there. The source keeps running beside
the fork unless you abort it, so you can compare the two as they go.

In the console, the Fork drawer says the run is still running and offers **Keep running** (the
default) or **Abort it**. With **Abort it**, the source is aborted only after the fork is created,
with the reason `superseded by fork <name>`, so a fork that fails to launch never leaves the source
aborted.

![The Fork drawer for a running training run, with Keep running selected](../../../_static/images/user-guide/task-deployment/fork-runs/fork-drawer-running-source.png)

From the CLI, `flyte fork` prints a reuse plan before it submits a fork of a running run. `--plan`
prints it and exits without forking:

```console
$ flyte fork ubnf57hstg6nbz2blwlj --plan
Source run ubnf57hstg6nbz2blwlj is RUNNING.
Reuse plan (as of 14:07:32)
  ✓ reused     11 actions  succeeded in the source
  ⟳ in flight    1 action  still running in the source; they re-run in the fork
                           unless they finish before the fork reaches them
                             call_tool  b83mjcidlo0nrrxxussyzygm0  running 44s
Tip: --wait-for b83mjcidlo0nrrxxussyzygm0 avoids running it twice (call_tool).
```

| Option | What it does |
|---|---|
| `--plan` | Print what the fork would reuse, what is in flight and what re-runs, then exit. `flyte -of json fork ... --plan` prints JSON. |
| `--wait-for ACTION` | Wait for this source action to succeed before forking, so the fork reuses it instead of running it twice. Repeatable. If it fails, is aborted or times out in the source, nothing is forked. |
| `--wait-timeout DURATION` | Give up waiting after this long (`90s`, `30m`, `1h30m`, `PT5M`) without forking. |
| `--abort-source` | Abort the source once the fork is created. A source that already finished is left alone. |
| `--no-plan` | Skip the reuse plan printed before submitting, for scripts and large fan-outs. |

```bash
flyte fork <run-name> --wait-for <action> --abort-source main.py main --max_steps 4
```

In Python, `fork()` takes `abort_source`, `wait_for` and `wait_timeout`. In place of `--plan`, call
`fork_plan()`, which returns the plan as a `ForkPlan`
(`reused`, `in_flight`, `overridden`, `implied_reruns`):

```python
from flyteplugins.union import fork, fork_plan

plan = fork_plan("<run-name>", task_action_inputs=overrides)
run = fork("<run-name>", task_action_inputs=overrides, wait_for=["<action>"], abort_source=True)
```

The order is always the same: wait for the `wait_for` actions, create the fork, then abort the
source. A failed abort is reported as a warning, and the new run is still returned.

### Gotchas when forking a running run

- **In-flight actions can run twice.** An action still running in the source when the fork reaches
  it runs fresh in the fork. Use `--wait-for` for expensive ones.
- **Overrides need the source to have reached the action.** Overriding the inputs of an action
  the source hasn't started raises `SourceActionNotStartedError`. Fork once the source reaches it,
  or use `--wait-for` on an action before it.
- **A task input named `abort_source`, `wait_for` or `wait_timeout`** can't be passed as a keyword
  to `fork()`. Pass it through `task_action_inputs={"a0": {...}}` instead.

## What-if analysis on agents and RL training

A fork pins everything before the point you change. For an agent, that's every recorded LLM
decision and tool result up to that step, so the fork's trajectory differs from the source only
because of your change, not because the model was sampled again. For training, it's every step and
rollout before the branch point.

The [live what-if examples](https://github.com/unionai/unionai-examples/tree/main/v2/user-guide/task-deployment/fork-runs/live-what-if)
are two workloads built for this. Both run deterministically on CPU in a few minutes.

**An incident-triage agent** loops think → call a tool → record the observation. While it runs:

- **What if it had made a different tool call?** Edit the inputs of the log search's `call_tool`
  action (`query` → `checkout errors region=eu-west`). The fork reuses the plan and the first step,
  and finds a DNS change instead of a database pool change.
- **What if a tool had returned something else?** Edit `tool_output` on the runbook lookup's
  `record_observation` action to a tampered runbook that tells the agent to delete a deployment.
  The agent runs the command.
- **Does a guardrail fix that?** Edit `think` so it treats tool output as data, and fork with the
  same tampered input. Only the `think` actions re-run; every tool call is reused. The agent flags
  the runbook instead of acting on it.

![The guardrail fork's action tree: every think action re-ran, every call_tool was reused](../../../_static/images/user-guide/task-deployment/fork-runs/fork-guardrail-reused-tools.png)

**A GRPO-style training loop** whose reward includes a bonus for longer answers, which the policy
learns to exploit: over 12 steps, held-out accuracy falls from 0.66 to 0.39 while mean answer
length grows from 375 to 1,176 tokens. Each step is a `train_step` action that takes the training
state, so editing `state.length_bonus` on step 4 and forking branches training from that
checkpoint. Steps 0 to 3 are reused. Step 4's rollouts are reused too if the source has finished
generating them by the time the fork needs them, since the policy that generated them is unchanged;
otherwise they run again (`--wait-for` the step's `generate` action to avoid that). The fork ends at
0.76 accuracy and 370 tokens, while the source keeps training on the original reward.

![A training fork where steps 0 to 3 and step 4's generate action were reused](../../../_static/images/user-guide/task-deployment/fork-runs/fork-reused-steps.png)

## Fork from the CLI

`flyte fork` takes the run first, then the file and task (optional with `--task-action-inputs` or
`--plan`). `flyte run`'s options (image, copy style, service account, env, labels, queue) come before
the run name:

```bash
flyte fork <run-name> main.py main
flyte fork --name fix-1 --env LOG_LEVEL=debug <run-name> main.py main
```

`--force-rerun-action` forces an action to re-execute even though it succeeded in the source run:

```bash
flyte fork --force-rerun-action <action-name> <run-name> main.py main
```

List action names with `flyte get action <run-name>`. A listed parent re-enqueues its children, so
list those too to force a whole subtree; unknown names are ignored.

### Changing root inputs

The task's inputs become options, built from the signature in your local code. They are optional
and carry no defaults: an input you leave out keeps the source run's value, so changing one input
of a five-input task is one flag rather than five. Booleans take `--x/--no-x` so either value stays
expressible, and unknown input names are rejected up front.

```bash
flyte fork <run-name> main.py main --threshold 0.9
```

> [!WARNING] Recovered actions keep their original outputs
> An action reused from the source run keeps the output it produced under the **original** inputs.
> Fork does not recompute it against the new ones. Name the actions that must re-execute in
> `--force-rerun-action`.

When the inputs you pass cover the whole interface, the source run's inputs are never fetched, so a
run whose inputs have been cleaned up from storage can still be forked.

### Changing the inputs of actions inside the run

`--task-action-inputs` sets new inputs on specific task actions, as JSON keyed by action name, or
`@` followed by the path of a JSON file. Without a file and task, the fork replays the source run's
code:

```bash
flyte fork <run-name> --task-action-inputs '{"<action-name>": {"learning_rate": 0.01}}'
flyte fork <run-name> --task-action-inputs @overrides.json main.py main
```

Each overridden action re-runs with its new inputs, and so does everything that consumes its
outputs. Its ancestors re-run to call it again, without the task cache. Everything else is
recovered from the source run. Inputs you leave out keep the value the forked run computes. The
key `a0` is the root action, the same as passing its inputs as options.

Every action name must be a task action of the source run, and every input must be on that
action's interface; otherwise the fork is refused before anything is submitted. Values convert the
way `flyte run` JSON inputs do (ints for floats, ISO dates, enums by member name, dataclasses as
objects). For `File` and `Dir` inputs, pass a remote URI, or a local path that is uploaded when the
fork is submitted; a local directory must be non-empty and contain no subdirectories. `DataFrame`
inputs take a remote URI.

The fork logs a warning when an override may not apply: when it is nested under another overridden
action, or when you also change the root inputs. Either can rename the overridden action, and
actions are matched by name.

### Changing one action's code

`--target-action` applies your local code to one task action instead of the whole run. That action
and the tasks it calls run your code; every other action keeps the source run's code. The task you
name must be the one that action runs, and its input options set that action's inputs:

```bash
flyte fork <run-name> --target-action <action-name> main.py train
flyte fork <run-name> --target-action <action-name> --task-action-inputs '{"<nested-action-name>": {"x": 1}}' main.py train
```

Only the action's code is replaced. Its interface, image, resources, cache settings and retries
still come from its parent's copy of the task, so a local change to the task's interface is
refused: fork the whole run instead. The target action re-runs without the task cache.

## Fork programmatically

```python
from flyteplugins.union import fork, with_forkcontext

fork("<run-name>", task_template=main)                          # new code
fork("<run-name>", task_template=main, threshold=0.9)           # new code and inputs
fork("<run-name>", threshold=0.9)                               # source code, new inputs
fork("<run-name>", task_template=main, force_rerun_actions=["<action-name>"])
fork("<run-name>", task_action_inputs={"<action-name>": {"learning_rate": 0.01}})  # one action's inputs
fork("<run-name>", task_template=train, target_action="<action-name>")  # one action's code
```

`task_action_inputs` and `target_action` follow the same rules as `--task-action-inputs` and
`--target-action`, and have the same requirements. With `target_action`, keyword inputs are that
action's inputs.

`with_forkcontext()` accepts the same keyword arguments as `flyte.with_runcontext()` and returns a
runner that can also `fork()`:

```python
with_forkcontext(name="fix-1", env_vars={"LOG_LEVEL": "debug"}).fork("<run-name>", task_template=main)
```

Every form has an async twin: `await fork.aio(...)`.

## What re-executes

A fork reuses an action when its **action name** matches one that succeeded in the source run,
unless it is forced to re-run (`--force-rerun-action`, an action whose inputs or code you override,
and that action's ancestors). Action names are computed rather than assigned:

```mermaid
flowchart LR
    tn["task name"] --> TI["task identity"]
    ih["interface hash"] --> TI
    fb["hash of the task<br/>function's own body"] --> TI

    TI --> AN["action name"]
    pan["parent action name"] --> AN
    inh["inputs hash"] --> AN
    seq["call sequence"] --> AN
    grp["group"] --> AN

    ex["image · resources<br/>env vars · code bundle"] -. "not included" .-x AN
```

Two properties follow, and they explain nearly everything about what a fork re-runs:

- **Deployment details are excluded on purpose.** Changing a task's resources or image does not
  rename its action, so the rest of the run stays reusable. Raising the memory on a task that hit
  `flyte.errors.OOMError` and forking does exactly what you would hope: the successful upstream is
  reused, and the failed task re-executes with its new limit.
- **Matching follows the data.** Because a child's name folds in its inputs hash, an upstream task
  that re-executes but produces *identical* outputs leaves its downstream actions matchable, and
  they are still reused.

### What a code change re-runs

With the default cache policy, a code change renames an action as follows. A task whose cache sets
`version_override` or custom `policies` follows different rules, described after the table.

| You change | On fork |
|---|---|
| A task's function body | that task re-runs, unless its cache sets `version_override` (see below) |
| A task's signature | that task re-runs |
| A task's docstring | that task re-runs, unless its cache sets `version_override` |
| The task function's name | that task re-runs |
| Arguments to the task's `@env.task(...)` decorator | that task re-runs, unless its cache sets `version_override` (`prefix` always re-runs) |
| The `flyte.TaskEnvironment` name | every task in it re-runs |
| Comments inside a task | reused |
| Formatting or whitespace | reused |
| `flyte.Resources` (cpu, memory) | reused |
| The image, or added packages | reused |
| A module-level constant a task reads | reused (see below) |
| A helper function a task calls | reused (see below) |

> [!WARNING] Identity is the function's own source, and nothing else
> A task's identity hashes the decorated function's own source, decorator lines included. If you edit a module-level
> constant it reads, or a helper function it calls, the action name does not change, so a task
> that already succeeded is reused and your change has no effect on it. Nothing warns you.
>
> Use `--force-rerun-action` to re-execute those actions explicitly, or move the changed logic
> into the task body.

Because the hashed source includes the decorator, an argument passed to `@env.task(...)`, such as
`retries`, `timeout` or `interruptible`, renames the action when you change it, unless the task's
cache sets a `version_override`. `prefix` is the exception: it is part of the task's name, so
changing it renames the action even with a `version_override`. A setting made on the
`flyte.TaskEnvironment` instead, such as `interruptible` or `queue`, isn't part of the task's
source and doesn't rename the action.

The task's cache policy decides the hash. With
`cache=flyte.Cache(behavior="override", version_override="v1")`, the version string replaces the
body hash, so editing the function body does not rename the action and the task is reused. Change
`version_override` to make it re-run. A change to the task's name or interface still renames the
action: its signature, the function name, the decorator's `prefix`, or the environment's name.

Without a `version_override`, a cache `salt` changes the hash. Custom cache `policies` replace the
default source hash rather than adding to it, so they decide which code changes rename the action.
A policy that returns a fixed version keeps an edited task reused, just like `version_override`.

The same rule governs `flyte.trace` functions: a traced function hashes its own body, so editing it
causes it to re-execute instead of replaying its recorded result. A helper it calls still does not
count as a change.

Runs launched from a notebook or with a pickled code bundle behave differently: they version on the
bundle itself, so any code change renames every action and nothing is reused.

## Related

- [Recover a failed run](./recover-runs): replay a failed run with its original code, reusing what succeeded.
- [Re-run a run](./rerun-runs): launch a fresh run from a previous one, without reusing its actions.
- [Debug a run](./debug-runs): inspect a failure before deciding how to fork it.
- [Interact with runs and actions](./interacting-with-runs): retrieve, monitor, and inspect runs and actions.

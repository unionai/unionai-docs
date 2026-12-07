---
title: Train an analyst agent with SkyRL
icon: briefcase
description: Make the rollout tier of agentic RL durable. SkyRL trains unchanged while each Harbor trial runs in its own Sandbox VM as a Flyte action, so a trainer crash, a dead sandbox, or a failed judge call costs one retry instead of the step.
weight: 5
variants: -flyte +union
---

# Train an analyst agent with SkyRL

> [!NOTE] Early access
> This tutorial uses [Sandbox VMs](../../../user-guide/vm-sandboxes/_index), which are in early access. The example runs them as microVMs by default, which need a microVM node pool in your data plane; without one, set `SANDBOX_RUNTIME=gvisor` to run them as [gVisor sandboxes](../../../user-guide/vm-sandboxes/runtimes) instead. The example pins `flyteplugins-union` 0.26.2.
>
> Full code is [on GitHub](https://github.com/unionai/unionai-examples/tree/main/v2/tutorials/agentic_rl_sandboxes), with a README.

Reinforcement learning (RL) for tool-using agents runs many multi-turn rollouts per training step. Each rollout works against its own stateful environment: files, MCP tools, and a verifier that checks the end state. Many rollouts are also scored by an LLM judge, which costs money per call. The trainer is the well-understood part, and the rollout tier is where runs fail: sandboxes are preempted or time out, judge APIs rate-limit or return errors, and a driver crash mid-step throws away every rollout in flight, including judge calls already paid for. Retries inside the trainer process die with that process, and nothing records which rollouts finished, with what reward, under which policy.

This tutorial keeps [SkyRL](https://github.com/NovaSky-AI/SkyRL)'s training loop unchanged and moves the rollout tier onto Union.ai. A custom SkyRL generator dispatches each [Harbor](https://github.com/laude-institute/harbor) trial as a Flyte action, and each trial runs in its own Sandbox VM, a copy-on-write fork of a world disk built once. Every trial and every judge call is a recorded action with its inputs, outputs, and lineage. A failure costs a retry of that one action, and a finished action never runs again.

We injected each of these failures and measured the recovery ([Durability, measured](#durability-measured)):

- A trainer crash gets its finished trials back from Flyte's record; only the trials in flight run again.
- A dead sandbox costs one trial retry, not the step: every killed sandbox's trial was retried, and none were lost.
- A judge call is billed once, even when its task is retried.
- A new rubric re-scores stored rollouts without regenerating them, or retrains and reuses step 1's trials.

[How the analyst example works](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md), next to the code, has the internals and every measurement in detail.

## The task

The task is an enterprise analyst's: the agent gets a company's files, spread across a PDF report, a budget spreadsheet, an inbox, and a slide deck, and a question whose right answer needs the sources reconciled. The agent searches and reads the files through tools served inside its sandbox, and submits a memo with the answer and its sources, which a verifier checks. The tutorial trains Qwen3-4B, with its thinking mode on, on these tasks with GRPO.

A **task** is one question about one company's files, plus the verifier that checks its answer. The example has three fictional companies, each a **world** with its own tasks. The model trains on two worlds and is evaluated on the third, which it never sees in training. Each training step picks 4 training tasks and runs each one 4 times. The files and tools are in [The worlds and tools](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#the-worlds-and-tools).

For example: "What was the Q3 gross margin in the East region, using the most recent figures?" The PDF has one cost figure, but the CFO corrected it by email after the report went out. A memo that stops at the PDF gets the margin wrong and fails the check ([the arithmetic](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#the-worlds-and-tools)).

## How it fits together

![One training step: the SkyRL trainer's generator sends each trial to a Flyte action on a CPU pod. One group is shown, 4 trials of one question, each driving its own Sandbox VM over tool calls, and every sandbox is forked from a world disk built once. Stacked cards behind the group stand for the other questions: 4 questions make 16 trials per step. The trials return tokens to the trainer, and a judge action scores each memo and returns the reward.](../../../_static/images/tutorials/agentic-rl-skyrl/architecture.svg)

A few RL terms, each in one sentence:

- A **policy** is the model being trained.
- A **trial** is one try at a task by the policy, from the first tool call to the memo. Its record, the model's turns and the tools' replies, is a **rollout**.
- A **reward** is the trial's score, from 0 to 1.
- A **group** is the 4 trials of the same task in one step; GRPO compares them with each other.
- A trial's **advantage** is how much better it scored than its group's average.
- **GRPO** (Group Relative Policy Optimization) is the training rule used here: it makes the choices in high-advantage trials more likely and the choices in low-advantage trials less likely.

Each training step runs 16 trials: 4 tasks, 4 trials each. Here is what runs where:

| Piece | Where it runs | What it does |
| --- | --- | --- |
| Trainer | The run's root Flyte task, on one GPU node (4× L40S), as a Ray job | SkyRL's training loop: FSDP training, vLLM serving the policy, a checkpoint after every step |
| Generator | Inside the trainer | Turns SkyRL's batch into 16 trials and sends each one to a Flyte action |
| Trial | A Flyte action on a small CPU pod | Runs a Harbor trial: the agent loop calls vLLM for each turn and runs tools in the sandbox |
| Sandbox | A Sandbox VM, a child action of the trial | Holds the files and the tool server. No network, no secrets. The verifier runs here after the agent stops |
| Judge | A Flyte action on a CPU pod | Calls an LLM to grade the memo against a rubric. The only place an API key exists |

The agent loop runs in the trial's pod, not in the sandbox. The sandbox has no network, so it can't reach the model, and it never holds a key. The trial reaches the tool server through the sandbox's port URL.

The trainer is a one-node Ray cluster: [Flyte's Ray plugin](../../../integrations/ray/_index) starts a head pod on the GPU node through `flyteplugins.ray.RayJobConfig`, and SkyRL's training workers and vLLM engines share it. To train across more GPU nodes, add worker nodes with the config's `worker_node_config` and raise SkyRL's node counts in `make_config`. The trials, sandboxes, and judge stay the same.

## Run it

You need:

- A Union.ai data plane with Sandbox VMs and a microVM node pool, with more sandbox slots than the trials you run at once ([sizing](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#scaling-the-trial-tier)). Without microVM nodes, set `SANDBOX_RUNTIME=gvisor` to run every sandbox, world builds included, as a [gVisor sandbox](../../../user-guide/vm-sandboxes/runtimes).
- One GPU node with 4× L40S and 300 GiB of local disk for checkpoints, exported weights, and caches. The held-out evaluation runs on it too: before training on SkyRL's inference engines, and after training on the final checkpoint, served with vLLM.
- An Anthropic API key for the judge, in a [secret](../../../user-guide/tasks/task-configuration/secrets) named `anthropic-api-key`. For a secret with another name, `export JUDGE_SECRET=<its name>` before you run.

Install the pinned packages, then run from the example's folder:

```bash
uv venv -p 3.12 && source .venv/bin/activate
uv pip install "flyte==2.15.1" "flyteplugins-union==0.26.2" "flyteplugins-ray==2.15.1" "harbor==0.27.0" \
  "mcp==2.3.0" "transformers==5.16.1" "anthropic==2.15.0"

# 1. Everything but the GPU: worlds, sandboxes, tools, verifier, and judge, with a scripted policy.
flyte run --copy-style all ops.py smoke

# 2. Train for 20 steps, with an evaluation on the held-out world before and after.
flyte run --copy-style all train.py train --steps 20

# 3. The same, with failures injected.
flyte run --copy-style all train.py train --steps 20 --failures '{"crash_at_step": 2, "crash_after_trials": 10,
  "crash_mode": "raise", "kill_sandbox_rate": 0.2, "judge_flake_rate": 0.3, "crash_before_checkpoint_at": 3}'

# 4. Re-score a finished run with a new rubric. No trial runs again.
flyte run --copy-style all ops.py rescore --run_name <run-name>

# 5. Or train again under the new rubric, reusing the first step's trials.
python ops.py fork <run-name>
```

Twenty steps is 5 passes over the training tasks: about 70 minutes and $12 of GPU node time, not counting the microVM nodes, the CPU pods, and the judge. That keeps the run cheap. The durability behavior is the same in longer runs, and real post-training runs are far longer.

By default, `train` uses Qwen3-4B with thinking on: the configuration whose baseline gave GRPO mixed rewards in every group. [Choosing the model](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#choosing-the-model) has the baselines.

`--copy-style all` ships the whole folder: the trial pods import modules the entry points load only when they need them. In the UI, the `train` action has one `trial` child per trial and one `judge` child per judged trial. Each `trial` has its sandbox session under it.

## What Union.ai adds

What a team running SkyRL with Harbor gets from moving the trial tier onto Union.ai:

| Situation | In a typical SkyRL and Harbor setup | With Union.ai |
| --- | --- | --- |
| The trainer process crashes mid-step | Trials run inside the generator or as tasks the trainer owns. After SkyRL resumes from its last checkpoint, the step's trials run again, unless you store trial results outside the process yourself. | Finished trials come back from Flyte's record, and only the trials in flight run again. See [the trainer crashes](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#the-trainer-crashes-in-the-middle-of-a-step). |
| One sandbox dies or times out | The generator retries the trial in process, and the retries die with the trainer. | One trial action retries on a fresh fork, and the step continues. See [a sandbox dies](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#a-sandbox-dies-mid-trajectory). |
| The judge fails after the API returned | When the judge runs in the verifier, a retried trial calls it again and is billed again, unless you cache verdicts yourself. | The traced call replays, with no second API call. See [the judge fails](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#the-judge-fails-after-its-api-call). |
| A step runs again after a crash | SkyRL runs the update again from its checkpoint, and the step's trials and judge calls run again too. | SkyRL runs the update again; the step's trials come back from Flyte in under a second. See [a training step runs again](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#a-training-step-runs-again). |
| You change the rubric | Comparing rubrics means generating the rollouts again, unless you built your own rollout store. | `rescore` judges stored rollouts again, or a recovered run retrains and reuses step 1's trials. See [re-score with a new rubric](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#re-score-with-a-new-rubric). |
| You debug one trial | Harbor writes each trial's agent and verifier logs to a trials directory on the machine that ran it, and the sandbox provider keeps its own logs, unless you ship both to shared storage. | Each trial is an action with its inputs, outputs, and logs, and its sandbox is a child action, in the UI and through `flyte.remote`. |
| You want a counterfactual from turn 3 | Run the trial again up to turn 3 in a new sandbox for each alternative. | `branch_trial` rebuilds the trial's sandbox once and forks the running sandbox per alternative, each fork ready in a few seconds. See [a trial forked mid-trajectory](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#a-trial-forked-mid-trajectory). |
| Each trial needs its world | The sandbox provider starts each trial's sandbox from the world's container image. | The world disk is built once and forked per trial, with the sandbox ready in about a second. See [a world built once](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#a-world-built-once-forked-per-trial). |

Two classes change. `UnionTrialGenerator` is a SkyRL `GeneratorInterface` that sends each trial to a Flyte action instead of running it in the trainer, and the same class serves SkyRL's synchronous and fully asynchronous trainers. `UnionSandboxEnvironment` is a Harbor environment provider that starts each trial on a fork of a world disk. Your agent keeps returning token-in, token-out output, and the masking rule for failed trials stays as it is.

## Durability, measured

Each injection is an input to `train` or `smoke`, off by default, and fires once: sandbox and judge failures on an action's first attempt, trainer crashes once per run. [What we broke and what happened](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#what-we-broke-and-what-happened) has each one in detail.

| Failure injected | What happened | Measured |
| --- | --- | --- |
| The trainer raises in the middle of a step | The retry resumes from the last checkpoint. Finished trials come back from Flyte; trials in flight run again under new names | Only the 4 trials in flight ran again |
| A trial's sandbox is killed mid-trial | The trial retries on a fresh fork of the world, and the step goes on | Every killed sandbox's trial retried, none lost |
| A `judge` task fails after its API call returned | The retry replays the traced call | No second API call, across 56 retried judge tasks |
| The trainer raises after a step's update, before its checkpoint | SkyRL runs the step again; its trials come back from Flyte | The step's 16 trials came back in under a second |
| A new rubric for a finished run | `rescore` judges every stored trial again; a recovered run retrains | 384 trials re-judged, none run again |
| A trial forked mid-trajectory, one copy per alternative | The trial's sandbox is rebuilt once and forked per alternative | Each fork ready in a few seconds |

![The failures run in the Union.ai console, with its Succeeded status outlined. Attempt 1 of 3 ended with the error "driver crash at step 2", and attempt 2 of 3 with "crash after step 3's update". Each attempt's selector and error card are outlined.](../../../_static/images/tutorials/agentic-rl-skyrl/ui-crash-attempts.png)

The failures run succeeded after both injected trainer crashes, each of which ended one attempt.

![The run that retrains under the new rubric, in the Union.ai console, with a Recover badge next to its status. Its build_world and trial actions are grey and took 0 seconds, and the selected trial shows "Recovered from" with the source run's name. The Recover badge and the Recovered from field are outlined.](../../../_static/images/tutorials/agentic-rl-skyrl/ui-recovered-trials.png)

In the run that retrains under the new rubric, the world builds and the first step's trials were reused from the source run, not run again.

## Results

After 20 steps, the held-out score rose from 0.37 to 0.46 over 128 trials, a small gain that isn't statistically significant at this size. The pitch here is durability, not training quality; [Results in detail](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#results-in-detail) has the per-task numbers.

## The code

This section shows the essential pieces. [How the analyst example works](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md) has the rest: the agent, the generator, a trial's identity, and masking.

### A trial in a sandbox

A trial is a Harbor trial whose environment is a Union.ai sandbox, through one class: `UnionSandboxEnvironment` in `harbor_union.py`, a Harbor `BaseEnvironment` provider. Its options name the world disk and the runtime. Its `start` gets the world disk, sizes the sandbox from the task's config, and opens one session on a copy-on-write fork of the disk. A session that doesn't start raises `InfrastructureError`:

{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/harbor_union.py" fragment="provider-start" lang="python" >}}

### The trial task

The `trial` task runs a Harbor trial with this provider. A sandbox failure that reaches it is raised again as `InfrastructureError`, so Flyte retries the trial:

{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/trial.py" fragment="trial-decorator" lang="python" >}}

### The trainer

SkyRL's training loop is unchanged. The `train` task is the run's root. At its core, it builds the world disks, sets up SkyRL with the example's experiment and generator, runs SkyRL's loop in a worker thread, and scores the final checkpoint on the held-out world:

{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/train.py" fragment="train-flow" lang="python" >}}

### Reruns after a trainer crash

When the trainer raises, Flyte aborts its trials in flight, and an aborted action can't run again under the same name. `survive_abort` in `trial.py` wraps every `trial` and `judge` call and gives an aborted one a new name:

{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/trial.py" fragment="survive-abort" lang="python" >}}

### The judge

The judge runs in its own task, the only one with the API key. It scores the memo, then weights the verifier's reward and the judge's score by the rubric:

{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/judge.py" fragment="judge-trace" lang="python" >}}

`@flyte.trace` replays the recorded call on a retry, the cache keys each verdict on the trial and the rubric, and a memo with no answer scores 0 without a call. [Judging](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#judging) explains each.

### A new rubric

Trying a new rubric costs only judge calls if the old trials can be read back instead of run again. `rescore` in `ops.py` reads every finished trial back from a run's actions with `flyte.remote.Action` and calls `judge` on each with the new rubric:

{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/ops.py" fragment="rescore" lang="python" >}}

## Limits

- Sessions don't take custom images, so the provider takes a world disk where a Harbor task would name a Docker image. See [Bring your own world](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md#bring-your-own-world).
- Sandboxes are CPU-only. The model runs on the trainer's GPUs, and the trial reaches it over the network.
- The runs train Qwen3-4B, which fits training and serving on one GPU node. Nothing in the trial tier depends on the model's size: a larger model needs more trainer GPUs, and the trials, sandboxes, and judge calls stay the same.
- With Flyte's Ray plugin, a trainer whose process dies without raising (an out-of-memory kill or a lost node) fails the run instead of using its retries: the plugin treats a failed Ray job as permanent unless the task left a recoverable error, and a raised error leaves one. The failures run therefore makes the trainer raise.
- The numbers on this page come from short training runs and a load test; see [How the analyst example works](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md) for their sizes.

## Related

- [How the analyst example works](https://github.com/unionai/unionai-examples/blob/main/v2/tutorials/agentic_rl_sandboxes/how-it-works.md): the internals and every measurement in detail.
- [Sandbox VMs](../../../user-guide/vm-sandboxes/_index): sessions, networks, and runtimes.
- [Harness evals and trace audits for agentic RL](../agentic-rl-evals/_index): check the harness before you train.
- [Error handling](../../../user-guide/tasks/task-programming/error-handling) and [Retries and timeouts](../../../user-guide/tasks/task-configuration/retries-and-timeouts).

---
title: Reward setup
description: Score rollouts with verifiers, reward functions, and LLM judges in their own CPU tier, without paying for a judge twice or regenerating rollouts to try a new reward.
icon: bullseye
weight: 2
variants: +flyte +union
---

# Reward setup

The reward turns what the policy did into the number the trainer optimizes. Most rewards combine some of these:

- **A verifier** checks a result against ground truth: an exact answer, a passing test suite, or a state the environment can confirm. It is deterministic and cheap.
- **A rule-based score** rewards properties of the output, such as the requested format or a length limit.
- **A judge** is a model that grades what a verifier can't check, such as helpfulness or efficiency. It is slower, costs money per call, and can fail.

In Flyte, scoring runs in its own CPU environment. It never holds a GPU, and its retries and timeouts are separate from generation and training.

## Write a verifiable reward

A verifiable reward is a plain Python function. This one gives 1.0 for the correct answer and 0.2 for using the required answer format:

{{< code file="/unionai-examples/v2/tutorials/rl_grpo_lora/rl_grpo_lora.py" fragment="reward" lang=python >}}

Keep the reward function outside of any task, so you can unit-test it against hand-labeled completions without running the loop.

## Score a group per task

A rule-based reward takes microseconds, so a task per completion would spend nearly all of its time starting containers. Score a whole group of completions in one task:

{{< code file="/unionai-examples/v2/tutorials/rl_grpo_lora/rl_grpo_lora.py" fragment="reward_env" lang=python >}}

{{< code file="/unionai-examples/v2/tutorials/rl_grpo_lora/rl_grpo_lora.py" fragment="score_group" lang=python >}}

The group is the unit the rollout task already returns, and the unit GRPO normalizes rewards over. Scoring at that granularity keeps reward observable as its own step in the UI, at a fraction of the task count. The driver scores each group as soon as its rollouts arrive. See [Training loop](./training-loop).

## Call a judge without paying for it twice

A judge call is an API request that costs money and can fail after it returns, for example while uploading the result. Wrap the call in `@flyte.trace`, so a retried task replays the recorded result instead of calling the judge again:

{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/judge.py" fragment="judge-trace" lang=python >}}

The `judge_flake_rate` lines make the task fail right after the call, so you can watch the retry replay it. After the call, `judge` combines both kinds of signal. The verifier's score, computed where the rollout ran, decides whether the answer is correct, and the judge grades the answer against a rubric. `rubric.verifier_weight` sets how the two add up to the reward. The task returns a typed `JudgeResult`, so each component is visible in the UI. See [Traces](../tasks/task-programming/traces).

Two more lines keep judging cheap:

- `cache=flyte.Cache(behavior="auto", salt=JUDGE_CACHE_SALT, ignored_inputs=("rerun",))` keys the verdict on the rollout and the rubric, so judging the same rollout with the same rubric again, in any run, makes no API call. The example's `survive_abort` increments `rerun` when it runs an aborted judge again, and `ignored_inputs` keeps `rerun` out of the key. A verdict reached on such a rerun is still a cache hit when you re-score below, which calls `judge` without `rerun`. Change the salt when the prompt, the judge model, or the verdict schema changes, because `cache="auto"` hashes only the task's own code. See [Caching](../tasks/task-configuration/caching).
- A rollout with no answer scores 0 without an API call. Without that check, criteria such as "makes no unsupported claims" hold for an empty answer, and the judge rewards giving up.

## Verify with a simulator

In some domains, a verifier is a simulation: a molecular-dynamics or docking run scores a proposed molecule, a physics simulation checks that a design holds up, and a robot simulator checks that a plan reaches its goal. A simulation verifier is deterministic and hard to argue with, but it is slow, and it often needs its own software stack and hardware.

Give the verifier its own task environment:

```python
import flyte

# The simulator's own image, with flyte installed in it
sim_image = flyte.Image.from_base("ghcr.io/your-org/md-simulator:1.4")

sim_env = flyte.TaskEnvironment(
    name="sim-verifier",
    image=sim_image,
    resources=flyte.Resources(cpu=8, memory="16Gi", gpu="L4:1"),
)


@sim_env.task(cache="auto", retries=1, timeout=flyte.Timeout(max_runtime=900))
async def simulate(candidate: str, protocol_version: str) -> float:
    ...  # run the simulation on the candidate and return a score
```

- **Its own image.** The simulator's dependencies stay out of the policy's and the trainer's images. Each verifier, and each environment, can use whatever image it needs.
- **Its own hardware.** The verifier gets the CPUs or GPU the simulation needs, and holds them only while it runs.
- **A cache keyed on the candidate.** Policies propose the same candidate many times, within a group and across iterations. With `cache="auto"`, a candidate that was already simulated is read from the cache, and a new `protocol_version` re-simulates everything. To make identical candidates launched at the same time wait for one simulation, use `cache=flyte.Cache(behavior="auto", serialize=True)`.
- **A timeout that ends in a score.** Decide what a simulation that doesn't finish earns. When `simulate` times out or fails after its retries, the scoring task that called it catches the error and returns the lowest reward, so the policy can't learn that a pathological candidate escapes scoring.

The policy controls only the candidate. Validate it before simulating, such as parsing a molecule or checking a design's bounds, and score an invalid candidate as wrong. Keep the simulation's parameters in the verifier, not in anything the policy writes. See [Rewards that resist hacking](./hard-to-game-rewards).

## Change the reward without regenerating rollouts

Reward design is iterative. When you change the rubric, the rollouts from earlier steps are still valid, and regenerating them costs GPU time. Pass the rubric to judging as an input, separate from generation, so a new rubric changes only the judging.

To see how a new rubric scores the same rollouts, read them back from the finished run with `flyte.remote.Action` and judge each one again:

{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/ops.py" fragment="rescore" lang=python >}}

No rollout runs again. Judging is the only cost, and a rubric the run already used costs nothing, because every verdict comes from the judge's cache.

{{< variant union >}}
{{< markdown >}}

To train again under the new rubric, recover the finished run with the rubric as a changed input:

```python
run = flyte.rerun("<run-name>", recover=True, rubric=new_rubric)
```

Recovery reuses an action when its name matches one that succeeded in the source run, and the name folds in the action's inputs and its parent's name. The root task always runs again, so a rollout it calls with unchanged inputs keeps its name and is reused. The first step's rollouts are reused this way, because the worlds and starting weights are the same. After the new reward changes the weights, later rollouts have different inputs and run again. For that boundary to fall in the right place, a rollout's inputs must identify the policy that produced it, for example with a version that hashes the rewards of every earlier step.

So call the rollouts from the run's root task, and keep the rubric out of their inputs: only judging takes it. If the loop runs in a child task that takes the rubric, that task gets a new name, and so does every rollout under it, so none is reused. In [Train an analyst agent with SkyRL](../../tutorials/reinforcement-learning/agentic-rl-skyrl/_index), `train` is the root and `trial` doesn't take the rubric, so a recovered run with a new rubric reuses the first step's trials. See [Recover a failed run](../tasks/task-deployment/recover-runs#changing-inputs) and [Fork a run](../tasks/task-deployment/fork-runs#what-re-executes).

{{< /markdown >}}
{{< /variant >}}

## Related

{{< variant union >}}
{{< markdown >}}

- [RL for LLMs with GRPO and LoRA](../../tutorials/reinforcement-learning/grpo-lora/_index): the verifiable reward and group scoring on this page.
- [Train an analyst agent with SkyRL](../../tutorials/reinforcement-learning/agentic-rl-skyrl/_index): the judge on this page, and re-scoring old rollouts with a new rubric.

{{< /markdown >}}
{{< /variant >}}

- [Training environment](./training-environment): what produces the trajectories you score.
- [Training loop](./training-loop): how rewards become advantages for the policy update.
- [Run model-written code safely](./training-environment#run-model-written-code-safely): sandbox the code a reward executes.
- [Rewards that resist hacking](./hard-to-game-rewards): graders and verifiers a policy can't game.
- [Evaluation gates](../project-patterns/software-development-lifecycle/evaluation-gates): score a model before it is promoted.

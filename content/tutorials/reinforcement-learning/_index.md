---
title: Reinforcement learning
icon: trophy
description: "Reinforcement learning for LLMs, agents, robots, and games: GRPO, agentic RL with SkyRL and sandboxes, harness evals and trace audits, grader red-teaming, LoRA ablation screens, rubric rewards on legal agents, humanoid locomotion, model-written rewards, and self-play."
weight: 10
variants: -flyte +union
sidebar_expanded: true
---

# Reinforcement learning

Reinforcement learning trains a policy from rewards instead of labels: the policy acts, a reward
scores what it did, and an update moves the policy toward what scored well. The loop is the same
everywhere, but where the time and the risk go is not. These tutorials cover very
different shapes of it.

{{< variant union >}}
{{< markdown >}}

| Tutorial | Policy | What makes it hard | What Union contributes |
| --- | --- | --- | --- |
| [RL for LLMs with GRPO and LoRA](./grpo-lora/_index) | An LLM, fine-tuned with a LoRA adapter | Generation, scoring, and training need different hardware in a tight loop | A warm pool of vLLM generators, a GPU trainer, and CPU reward workers, with checkpoints |
| [Teach a humanoid to run](./humanoid-locomotion/_index) | A Unitree G1 humanoid in MuJoCo | Hundreds of millions of simulation steps | 8,192 simulated robots on one GPU, a live video report, and a published policy |
| [Reward design with Claude and sandboxes](./eureka-reward-design/_index) | PPO on MountainCar, with rewards written by Claude | Every candidate reward is untrusted code and a training run | A sandbox per training run, a warm CPU pool for the fan-out, and traced LLM calls |
| [Self-play league for Connect Four](./self-play-league/_index) | A Connect Four agent trained against its past selves | Measuring progress when the opponent keeps changing | A warm GPU learner, match fan-out on CPUs, Elo, and an app to play the champion |
| [Train an analyst agent with SkyRL](./agentic-rl-skyrl/_index) | An LLM agent answering questions from a company's PDFs, spreadsheets, and email | Long, failure-prone trials and LLM judges that are expensive to re-run | A Sandbox VM per trial, forked from a world built once, and trials, judge calls, and re-scoring that survive crashes |
| [Harness evals and trace audits for agentic RL](./agentic-rl-evals/_index) | A tool-using agent before training, and published trajectories after it | Harness bugs move reward like training does, and traces are too many to read by hand | A versioned harness, a cached cell per (task, harness, model, pass), and re-labeling without re-downloading |
| [Red-team your RL grader](./grader-red-team/_index) | Coding-agent submissions, from an honest fix to six known exploits | A grader that trusts the workspace pays for edited tests, exit-early tricks, and objects that equal anything | A cached cell per (task, policy, grader), so a new grader re-grades stored submissions and a new exploit runs only its own cells |
| [Can a LoRA screen pick the right RL ablation?](./lora-ablation-screen/_index) | Qwen3-0.6B trained with GRPO, as LoRA adapters and at full weight | Full-weight ablations are expensive, and a cheap screen is only useful if it ranks arms the same way | One durable action per arm on its own GPU, and a cached screen that runs only new arms |
| [Concurrent RL runs on a shared base model](./multi-lora-rl/_index) | One LoRA adapter per skill on a shared LLM | Several runs at once, each needing GPUs, a review, and an endpoint | Shared warm GPU replicas, autoscaling, checkpoints, a review per run, and an autoscaling app per approved model |
| [Rubric rewards and checkpoints on Harvey's LAB](./legal-agent-rl/_index) | US open-weight legal agents (gpt-oss, Nemotron) on Harvey's Legal Agent Benchmark | An LLM judge grades long rubrics, nodes come from a GPU market and get taken back, and picking a checkpoint is an eval matrix | LAB's harness in a pod, traced rollouts and grades that survive a reclaimed node, re-weighting rewards over cached verdicts, and cached checkpoint cells |

{{< /markdown >}}
{{< /variant >}}

{{< grid >}}

{{< variant union >}}
{{< link-card target="grpo-lora" icon="trophy" title="RL for LLMs with GRPO and LoRA" >}}
Train a reasoning-style RL loop for an LLM with GRPO and LoRA, orchestrated by plain Flyte async tasks on a warm vLLM pool.
{{< /link-card >}}
{{< /variant >}}

{{< variant union >}}
{{< link-card target="humanoid-locomotion" icon="person-walking" title="Teach a humanoid to run" >}}
Train a running gait for the Unitree G1 humanoid with Brax PPO over MuJoCo MJX, 8,192 simulated robots on one GPU, with a live video report and a published policy.
{{< /link-card >}}
{{< /variant >}}

{{< variant union >}}
{{< link-card target="eureka-reward-design" icon="magic" title="Reward design with Claude and sandboxes" >}}
An Eureka-style loop where Claude writes reward functions, every candidate trains a policy inside a sandbox, and the best one's training statistics guide the next generation.
{{< /link-card >}}
{{< /variant >}}

{{< variant union >}}
{{< link-card target="self-play-league" icon="grid-3x3" title="Self-play league for Connect Four" >}}
Train a Connect Four agent by self-play against a league of its past selves, rate every snapshot with Elo, and serve the champion as an app you can play against.
{{< /link-card >}}
{{< /variant >}}

{{< variant union >}}
{{< link-card target="agentic-rl-skyrl" icon="briefcase" title="Train an analyst agent with SkyRL" >}}
Make the rollout tier of agentic RL durable. SkyRL trains unchanged while each Harbor trial runs in its own Sandbox VM as a Flyte action, so a trainer crash, a dead sandbox, or a failed judge call costs one retry instead of the step.
{{< /link-card >}}
{{< /variant >}}

{{< variant union >}}
{{< link-card target="agentic-rl-evals" icon="clipboard-check" title="Harness evals and trace audits for agentic RL" >}}
Treat the agent harness as a versioned input, cache every eval cell, and mine published RL traces for failure modes before you train.
{{< /link-card >}}
{{< /variant >}}

{{< variant union >}}
{{< link-card target="grader-red-team" icon="shield-check" title="Red-team your RL grader" >}}
Run known reward-hacking exploits against your grader before you train, as a cached matrix of (task, policy, grader) cells, and harden the grader until it pays only for real fixes.
{{< /link-card >}}
{{< /variant >}}

{{< variant union >}}
{{< link-card target="lora-ablation-screen" icon="sliders" title="Can a LoRA screen pick the right RL ablation?" >}}
Train the same GRPO loss-aggregation arms as LoRA adapters and at full weight, one durable action per arm, and check whether the two rankings agree.
{{< /link-card >}}
{{< /variant >}}

{{< variant union >}}
{{< link-card target="multi-lora-rl" icon="layers" title="Concurrent RL runs on a shared base model" >}}
End-to-end RL for several skills at once: concurrent GRPO runs share warm GPUs and one copy of the base model, checkpoint every iteration, autoscale, pause for a review, and serve each approved model.
{{< /link-card >}}
{{< /variant >}}

{{< variant union >}}
{{< link-card target="legal-agent-rl" icon="briefcase" title="Rubric rewards and checkpoints on Harvey's LAB" >}}
Run Harvey's Legal Agent Benchmark through Flyte on US open-weight models, audit what a rubric reward pays for and how noisy its judge is, test whether padding buys rubric points, and pick a checkpoint with a cached eval matrix and a pairwise tournament.
{{< /link-card >}}
{{< /variant >}}

{{< /grid >}}

## Related

- [Reinforcement learning](../../user-guide/reinforcement-learning/_index) in the user guide: environments, rewards, rollouts, the training loop, and evaluation.

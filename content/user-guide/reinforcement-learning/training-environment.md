---
title: Training environment
description: Set up what the policy acts in, from datasets of verifiable problems to simulators and sandboxed agent environments, with each episode isolated and reproducible.
icon: globe2
weight: 1
variants: +flyte +union
---

# Training environment

The environment is what the policy acts in and what produces the observations a reward scores. Its shape depends on the task:

| Environment | Example | Each episode is |
|---|---|---|
| A dataset of verifiable problems | Math word problems with known answers | One prompt, and the completions the policy samples for it |
| A simulator | A MuJoCo or Brax physics model | A trajectory of observations, actions, and rewards |
| A sandboxed world | A filesystem and tools an agent explores | A multi-turn trajectory of tool calls and their results |

Whatever the shape, the environment has to be cheap to reset, isolated between episodes, and reproducible, so that a retried episode produces the same result.

## Use a dataset as the environment

For RL on reasoning tasks, the environment is a set of prompts with checkable answers. The driver samples a batch each iteration, and the reward compares each completion with the answer. Load the dataset in a task with `cache="auto"`, or bundle a small one with the code. The loop on these pages rotates through a fixed list of prompts:

```python
def _sample_prompts(iteration: int) -> list[tuple[str, str]]:
    start = (iteration * PROMPTS_PER_ITER) % len(DATASET)
    return [DATASET[(start + i) % len(DATASET)] for i in range(PROMPTS_PER_ITER)]
```

Sampling deterministically from the iteration number means a resumed loop picks up the same prompts it would have used.

## Build a world once and share it

An agentic environment is a world the policy explores, such as a directory of documents, a repository, or a database. Building it can take longer than an episode, so build each world once in a cached task and pass it to every episode:

{{< variant flyte >}}
{{< markdown >}}

```python
@env.task(cache="auto")
async def build_world(world_id: str) -> flyte.io.Dir:
    root = Path(tempfile.mkdtemp()) / world_id
    write_world_files(world_id, root)  # your code: the documents, repository, or database
    return await flyte.io.Dir.from_local(str(root))


@env.task(retries=1, timeout=flyte.Timeout(max_runtime=300))
async def run_episode(episode_id: str, world: flyte.io.Dir) -> Trajectory:
    local = await world.download(tempfile.mkdtemp())  # this episode's own copy
    ...
```

The world is a `flyte.io.Dir` in your object store. Each episode downloads its own copy into a new directory, so changes one episode makes to its files never reach another. Pass the directory to `download()`: without one, local runs hand every episode the same directory.

{{< /markdown >}}
{{< /variant >}}
{{< variant union >}}
{{< markdown >}}

Build the world in a [Sandbox VM](../vm-sandboxes/_index) and commit its disk. This build installs the tools, writes the files, checks every task against its verifier, and returns the disk:

{{< /markdown >}}
{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/trial.py" fragment="build-world" lang=python >}}
{{< markdown >}}

The build sandbox can reach PyPI and nothing else, and it runs only this script. Each episode then opens its own sandbox on a copy-on-write fork of the disk. In the example, a Harbor environment provider opens it in `start`, once per trial, with the task's network policy (no network for these tasks):

{{< /markdown >}}
{{< code file="/unionai-examples/v2/tutorials/agentic_rl_sandboxes/harbor_union.py" fragment="provider-start" lang=python >}}
{{< markdown >}}

An episode's writes stay in its fork, so they never reach another episode or the world disk. See [Save and fork disks](../vm-sandboxes/persist-and-fork).

{{< /markdown >}}
{{< /variant >}}

`cache="auto"` on the build task means every run, including one that re-scores old episodes with a new reward, gets the same world. That keeps the cache keys of the downstream tasks stable.

## Run each episode in its own task

Running an episode as its own task gives it the properties an environment needs:

- **Isolation.** Each episode gets a fresh container, so a policy that deletes files or fills the disk only affects its own episode.
- **Limits.** `timeout=flyte.Timeout(max_runtime=300)` stops an episode that loops forever, and `retries=1` reruns one that hits a transient failure.
- **Reproducibility.** Seed the episode's randomness from its ID, so a retry produces the same trajectory instead of a different one.
- **Separate sizing.** The environment tier gets CPU and memory for the simulator or tools, with no GPU.

Episodes are independent, so the driver launches all of them at once with `asyncio.create_task` and collects them with `asyncio.as_completed`. It awaits each episode in a `try` block, so an episode that still fails after its retries is skipped instead of failing the iteration. See [Training loop](./training-loop).

## Environments that are live machines

For coding agents, computer-use agents, and physical AI, the environment is a running machine: a shell with a repository, a desktop or browser the policy controls through screenshots and input events, or a robot simulator stepped by the policy's actions. Every episode needs its own copy of that machine, and an RL step can launch thousands of them.

- **Give every environment its own image.** A repository's toolchain, a browser with a virtual display, and a physics simulator have nothing in common. Give each its own `TaskEnvironment` with its own `flyte.Image`, so an episode starts on the exact stack it needs.
- **Start each episode from the same snapshot.** Build the machine's state once, such as a checked-out repository with dependencies installed, a logged-in browser profile, or a scene file, and start every episode from a copy of it. Don't share a running machine between episodes.
- **Grade in a fresh copy.** Apply the policy's outputs to a new copy of the snapshot and grade there, not in the machine the policy controlled. See [Rewards that resist hacking](./hard-to-game-rewards#grade-outside-the-policys-reach).
- **Keep the actions with the trajectory.** For computer use, store the screenshots and input events. For simulators, store the action sequence and the seed. A stored trajectory can be replayed, audited, and re-scored without running the policy again.

{{< variant union >}}
{{< markdown >}}

On {{< key product_name >}}, a Sandbox VM, in early access, can be this machine, as in the world build above. It runs the platform's base image, not your `flyte.Image`: install the stack once and commit the disk. It starts with no outbound network, and you open only what the episode needs. See [Network and security](../vm-sandboxes/network-and-security).

{{< /markdown >}}
{{< /variant >}}

## Run model-written code safely

When the policy writes code that runs during an episode or during scoring, such as a generated function and the test suite that checks it, run that code in a sandbox rather than in the task's own process. See [Code sandboxing](../agents/sandboxing/code-sandboxing), and the [MLE bot](../../tutorials/agents/mle-bot/_index) tutorial for an agent whose generated code runs in a sandbox.

## Serve the environment as an app

Some environments are long-running servers that clients step through over HTTP, such as an environment that keeps game state between calls. Deploy the server as an [app](../apps/_index) and connect to it from the rollout tasks by its URL. The app scales and restarts independently of the training loop, and any number of rollout tasks can share it.

## Related

- [Reward setup](./reward-setup): score what happened in each episode.
- [Rewards that resist hacking](./hard-to-game-rewards): grade episodes in a way the policy can't game.
- [Inference rollouts](./inference-rollouts): generate the policy's actions.

{{< variant union >}}
{{< markdown >}}

- [Train an analyst agent with SkyRL](../../tutorials/reinforcement-learning/agentic-rl-skyrl/_index): the world disk and per-episode sandboxes on this page, in a complete loop.

{{< /markdown >}}
{{< /variant >}}

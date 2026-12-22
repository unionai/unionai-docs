---
title: Can a LoRA screen pick the right RL ablation?
icon: sliders
description: Train the same GRPO loss-aggregation arms as LoRA adapters and at full weight, one durable action per arm, and check whether the two rankings agree.
weight: 7
variants: -flyte +union
---

# Can a LoRA screen pick the right RL ablation?

An RL ablation table is expensive when every row is a full-weight run. A cheaper screen, such as LoRA adapters, is only useful if it ranks the rows the same way the full-weight runs do. This tutorial runs that check for one ablation: how the GRPO policy loss is averaged over a batch.

- **`token_mean`** pools every token in the batch, so long completions carry more of the gradient.
- **`sequence_mean`** weights every completion equally, whatever its length (original GRPO).
- **`prompt_mean`** weights every prompt group equally and pools tokens within a group (DAPO-style).

Mercor's [397B SkyRL guide](https://www.mercor.com/blog/training-frontier-knowledge-work-agents-a-397b-rl-training-guide-with-skyrl/) picked `prompt_mean` from 13 full-weight ablations on a 35B model, where trajectories ran from 2k to 128k tokens. The screen trains each aggregation at full weight and as LoRA adapters at several ranks, on Qwen3 models and MATH problems, then reports whether the rankings agree and how sure it can be. Single-turn math says nothing direct about long-horizon agentic RL.

The results of an 84-arm screen on Qwen3-4B and Qwen3-8B are in [What 84 RL runs say about screening ablations with LoRA](https://www.union.ai/blog-post/rl-recipe-lora-screen).

> [!NOTE]
> Full code is available [on GitHub](https://github.com/unionai/unionai-examples/tree/main/v2/tutorials/lora_ablation_screen).
> You need a Hugging Face token stored as a secret named `HF_TOKEN`.
> Create it with `flyte create secret HF_TOKEN --value <your token>` (see [Secrets](../../../user-guide/tasks/task-configuration/secrets)).

## Run it

```bash
git clone https://github.com/unionai/unionai-examples
cd unionai-examples/v2/tutorials/lora_ablation_screen
python lora_screen.py --model Qwen/Qwen3-0.6B --ranks 16 --seeds 3
```

That run trains 24 arms on Qwen3-0.6B: full weight and LoRA rank 16, three aggregations, three seeds, plus a learning-rate sweep for each. The defaults are larger:

| Command | Arms | GPU per arm |
| --- | --- | --- |
| `python lora_screen.py --model Qwen/Qwen3-0.6B --ranks 16 --seeds 3` | 24 | `L4` |
| `python lora_screen.py` | 72 | `L4` |
| `python lora_screen.py --model Qwen/Qwen3-4B` | 72 | `L40S` |
| `python lora_screen.py --scale` | 216 (0.6B, 4B and 8B) | `L4` or `L40S` |

Under `--scale`, `--ranks` and `--seeds` apply to every model size. A 4B or 8B arm runs for hours: in the 40-step screen from the post, each arm took about 9 to 21 hours on an `L40S`. Start small.

Full-weight arms also need host RAM: about 94 GiB for Qwen3-4B and 169 GiB for Qwen3-8B. The arms' pod template keeps them off `g6e.48xlarge` nodes. If your `L40S` GPUs are only on that instance type, edit `AVOID_NODES` in `lora_screen.py`.

## An arm is a row of the ablation table

Everything that defines an arm is a field on `Arm`, so the arm is its own cache key. `ScreenConfig` holds what every arm shares, and changing it retrains every arm. `Plan` says which arms to run. When the plan grows, arms already trained come back from the cache.

{{< code file="/unionai-examples/v2/tutorials/lora_ablation_screen/lora_screen.py" fragment="arms" lang="python" >}}

The algorithm defaults in `ScreenConfig` follow the config of Mercor's 35B ablations: 16 prompts × 16 samples per step, no standard-deviation normalization of advantages, zero-variance groups dropped and refilled, and AdamW weight decay 0.01. Completions run up to 3,072 tokens with thinking off, and an overlong completion scores 0.

Each family (full weight, and each LoRA rank) gets its own learning rate. The screen sweeps three rates on `token_mean`, with a seed the main arms don't use, and scores them on 800 problems held out from the training split. The best rate is then used for every aggregation and seed in that family, so the test set never picks a learning rate. To skip a family's sweep, set `Plan.fixed_lr` for its mode.

## The loss aggregations

The aggregations differ only in the per-sequence weight applied to the policy-gradient term. Each weighting keeps the loss on the same scale, so the arms in a family share a learning rate.

{{< code file="/unionai-examples/v2/tutorials/lora_ablation_screen/lora_screen.py" fragment="aggregation" lang="python" >}}

## Check whether the choice can matter

Before you pay for a screen, `probe` samples the base model the way the first step of an arm would. It reports `agg_tv`: how differently `token_mean` and `prompt_mean` would split the gradient over that batch, from 0 (identically) to 1. If `agg_tv` is near zero, no number of seeds will separate the aggregations, so skip the screen. The probe also reports completion-length spread, truncation, and the share of prompt groups whose samples all score the same.

{{< code file="/unionai-examples/v2/tutorials/lora_ablation_screen/lora_screen.py" fragment="probe" lang="python" >}}

Run it from the example's directory:

```python
import flyte
import lora_screen as m

flyte.init_from_config()
print(flyte.run(m.probe_settings, cfgs=[m.ScreenConfig(base_model="Qwen/Qwen3-4B")]).url)
```

## One arm, one durable action

`train_arm` runs a whole arm on one GPU. Each step samples a batch with vLLM and scores it. It keeps the prompt groups whose samples don't all score the same, and samples more prompts until it has 16, in at most four rounds. Then it takes one GRPO step with the arm's aggregation. After the last step, the arm is evaluated greedily on the validation and test problems.

{{< code file="/unionai-examples/v2/tutorials/lora_ablation_screen/lora_screen.py" fragment="train_arm" lang="python" >}}

Three details matter for a fair comparison:

- **Token-in, token-out.** vLLM returns the prompt and completion token IDs it sampled, and the trainer computes log-probabilities over exactly those IDs. Nothing is re-tokenized.
- **vLLM runs in a subprocess.** Each step starts vLLM, samples, and exits, so the sampler releases its GPU memory before training.
- **A full-weight arm fits on one GPU.** The GPU holds a bf16 working copy of the model. fp32 master weights, gradients, and AdamW state live in host RAM, and the optimizer steps on the CPU. A LoRA arm trains fp32 adapters on a frozen bf16 base. `arm_resources()` sizes the GPU and host RAM for each arm before it runs.

The task has `cache="auto"` and `retries=1`. A failed arm retries on its own without touching the other arms. A finished arm comes back from the cache when you rerun the screen.

## The screen

`screen` sweeps the learning rates, fans out the arms in parallel, evaluates the base model once, and writes a report with **Summary**, **Arms**, **Learning rates**, and **Cost** tabs.

{{< code file="/unionai-examples/v2/tutorials/lora_ablation_screen/lora_screen.py" fragment="screen" lang="python" >}}

A failed arm leaves a gap in the table instead of failing the screen. To leave out arms that are still training in another run, list them in `Plan.hold`. Add an arm to the plan and rerun, and only the new arm trains.

`scale_screen` runs `screen` for several model sizes and adds a side-by-side report. This reproduces the 84-arm grid from the post: two aggregations, six seeds, 40 steps, and fixed learning rates, so there is no sweep.

```python
import flyte
import lora_screen as m

flyte.init_from_config()
common = dict(aggregations=["token_mean", "prompt_mean"], seeds=list(range(6)),
              fixed_lr={"full": 3e-6, "lora": 1e-4})
requests = [
    m.ScaleRequest(cfg=m.ScreenConfig(base_model="Qwen/Qwen3-4B", steps=40),
                   plan=m.Plan(lora_ranks=[16, 64, 256, 512], **common)),
    m.ScaleRequest(cfg=m.ScreenConfig(base_model="Qwen/Qwen3-8B", steps=40),
                   plan=m.Plan(lora_ranks=[512], **common)),
]
print(flyte.run(m.scale_screen, requests=requests).url)
```

## Read the results

For each family, the report gives:

- each aggregation's mean accuracy over seeds, with a 95% interval;
- the paired difference between aggregations, taken within a seed;
- the seed-to-seed standard deviation, the screen's noise floor;
- the smallest difference the seeds can detect;
- from a paired bootstrap over seeds, the odds that the family picks the same winner as full weight.

Treat a difference smaller than the detectable difference as a tie. Seed noise is larger than it looks: three identical full-weight Qwen3-0.6B runs, differing only in GPU nondeterminism, scored 49.0%, 52.7%, and 58.0%.

In the post's 84-arm screen, the base models scored 80.2% (Qwen3-4B) and 80.6% (Qwen3-8B), and 40 steps added 4 to 6 points to every arm. LoRA learned as much as full weight. Pooled over all 42 pairs, `prompt_mean` minus `token_mean` was −0.11 points (95% interval −0.5 to +0.3), so the LoRA and full-weight screens both called a tie. Six seeds could detect differences of 1.4 to 2.7 points. The grid took about 1,070 `L40S` GPU-hours.

## Related

- [RL for LLMs with GRPO and LoRA](../grpo-lora/_index) builds a single-arm GRPO loop with a warm vLLM pool.
- [Harness evals and trace audits for agentic RL](../agentic-rl-evals/_index) covers the eval side of the same campaign.

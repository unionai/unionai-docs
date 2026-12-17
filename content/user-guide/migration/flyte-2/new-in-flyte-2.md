---
title: New in Flyte 2
description: What Flyte 2 adds on top of batch orchestration, starting with long-running services.
icon: stars
weight: 11
variants: +flyte +union
---

# New in Flyte 2: patterns that weren't possible in Flyte 1

Flyte 1 was a batch orchestration system: everything ran as a finite DAG that started, did work, and finished. Flyte 2 keeps all of that and adds **long-running services**, **high-throughput batch inference**, and **sandboxed code execution** — so the same project that trains your model can also serve it, host a dashboard, saturate a GPU, or run LLM-generated code in a sandbox. There is no v1 counterpart to migrate here; these are net-new capabilities.

## Real-time inference and model serving

Instead of scoring a batch and exiting, you can stand up an always-on REST endpoint from a `FastAPIAppEnvironment` and deploy it with `flyte.deploy`. The app can load a model artifact produced by one of your training tasks.

{{< code file="/unionai-examples/v2/user-guide/build-apps/fastapi/ml_model_serving.py" fragment="ml-model" lang="python" >}}

See [Build apps](../../apps/build-apps/_index) and [Serve and deploy apps](../../apps/serve-and-deploy-apps/_index).

## LLM serving

For serving large language models, the `flyteplugins-vllm` integration gives you a production-grade vLLM server (with autoscaling to zero) in a few lines.

{{< code file="/unionai-examples/v2/user-guide/build-apps/vllm/basic_vllm.py" fragment="basic-vllm-app" lang="python" >}}

See [vLLM](../../inference/self-hosted-endpoints/vllm) and the other [Native app integrations](../../apps/native-app-integrations/_index) (SGLang, Streamlit, FastAPI).

## App serving (dashboards and APIs)

Any web app — a Streamlit dashboard for exploring results, a Gradio demo, a Flask backend — runs as an `AppEnvironment`. Configure the image, resources, port, autoscaling, and a custom subdomain, then `flyte.serve` it.

{{< code file="/unionai-examples/v2/user-guide/configure-apps/hello-world-app.py" fragment="app-env" lang="python" >}}

See [Introducing apps](../../get-started/core-concepts/introducing-apps) and [Configure apps](../../apps/configure-apps/_index).

## Dynamic batching for GPU inference

For in-process batch inference, `DynamicBatcher` from `flyte.extras` keeps an expensive GPU saturated: async producers load and preprocess data concurrently while a single consumer feeds the model in optimally-sized batches, with built-in backpressure. This replaces the Flyte 1 pattern of standing up a separate inference server just to get request batching.

```python
import asyncio
from flyte.extras import DynamicBatcher

async with DynamicBatcher(
    process_fn=run_inference,   # takes a batch, returns results in the same order
    target_batch_cost=1000,     # cost budget per batch
    max_batch_size=64,          # hard cap on records per batch
    batch_timeout_s=0.05,       # max wait before dispatching a partial batch
) as batcher:
    futures = [await batcher.submit(record) for record in records]
    results = await asyncio.gather(*futures)
```

`submit()` is non-blocking and returns a `Future`; when the queue is full it applies backpressure automatically. See [Batch inference](../../inference/batch-inference), which also covers `TokenBatcher` for token-aware LLM batching.

## Sandboxed code execution

`flyte.sandbox.create()` runs arbitrary Python code or shell commands inside an ephemeral, single-use Docker container — built on demand from declared dependencies, executed once, then discarded. Only declared inputs go in and only declared outputs come back. This limits the data Flyte passes, not what the code can reach. The container runs as an ordinary task pod. The code has the pod's network access and any environment variables and secrets you give the sandbox.

{{< code file="/unionai-examples/v2/user-guide/sandboxing/code_sandbox.py" fragment="create" lang="python" >}}

Call it from a task with `await sum_sandbox.run.aio(n=10, conditional=True)`. See [Code sandboxing](../../agents/sandboxing/code-sandboxing). **Code mode** (programmatic tool calling), where an agent writes a whole program instead of emitting one tool call at a time, uses a different sandbox. `flyte.sandbox.orchestrate_local()` runs the program in the Monty-based orchestration sandbox, which starts no container. See [Programmatic tool calling for agents](../../agents/sandboxing/code-mode).

## Next

- [Gotchas and caveats](./gotchas-and-caveats) — caveats of the new execution model
- [Hybrid v1 and v2 pipelines](./hybrid-pipelines) — calling between v1 and v2 during the transition

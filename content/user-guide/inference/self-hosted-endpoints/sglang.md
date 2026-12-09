---
title: SGLang
description: Deploy an SGLang model server for fast structured generation.
icon: cpu
weight: 2
variants: +flyte +union
---

# SGLang

SGLang is a fast structured generation library for large language models (LLMs). Flyte provides `SGLangAppEnvironment` for deploying SGLang model servers.

## Installation

First, install the SGLang plugin:

```bash
pip install flyteplugins-sglang
```

## Basic SGLang endpoint

Here's a simple example serving a HuggingFace model:

{{< code file="/unionai-examples/v2/user-guide/build-apps/sglang/basic_sglang.py" lang=python >}}

## Using prefetched models

You can use models prefetched with `flyte.prefetch`:

{{< code file="/unionai-examples/v2/user-guide/build-apps/sglang/sglang_with_prefetch.py" lang=python >}}

## Model streaming

`SGLangAppEnvironment` supports streaming models directly from blob storage to GPU memory, reducing startup time.
When `stream_model=True` and the `model_path` argument is provided with either a `flyte.io.Dir` or `RunOutput` pointing
to a path in object store:

- Model weights stream directly from storage to GPU
- Faster startup time (no full download required)
- Lower disk space requirements

> [!NOTE]
> The contents of the model directory must be compatible with the SGLang-supported formats, e.g. the HuggingFace model
> serialization format. With tensor parallelism (`--tp` above 1), the streaming loader reads only per-rank sharded files
> (`model-rank-{rank}-part-*.safetensors`), so to serve an unsharded model on multiple GPUs, set `stream_model=False`.

## Custom SGLang arguments

Use `extra_args` to pass additional arguments to SGLang:

```python
sglang_app = SGLangAppEnvironment(
    name="custom-sglang-app",
    model_hf_path="Qwen/Qwen3-0.6B",
    model_id="qwen3-0.6b",
    extra_args=[
        "--context-length", "8192",  # Maximum context length
        "--mem-fraction-static", "0.8",  # Memory fraction for static allocation
        "--trust-remote-code",  # Trust remote code in models
    ],
    resources=flyte.Resources(cpu="4", memory="16Gi", gpu="L40s:1"),
    # ...
)
```

See the [SGLang server arguments documentation](https://docs.sglang.io/advanced_features/server_arguments.html) for all available options.

## Using the OpenAI-compatible API

Once deployed, your SGLang endpoint exposes an OpenAI-compatible API:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://your-app-url/v1",  # SGLang endpoint
    api_key="your-api-key",  # If you passed an --api-key argument
)

response = client.chat.completions.create(
    model="qwen3-0.6b",  # Your model_id
    messages=[
        {"role": "user", "content": "Hello, how are you?"}
    ],
)

print(response.choices[0].message.content)
```

> [!TIP]
> If you passed an `--api-key` argument, you can use the `api_key` parameter to authenticate your requests.
> See [secret-based authentication](../../apps/build-apps/secret-based-authentication#deploy-sglang-app-with-authentication) for more details on how to pass auth secrets to your app.

## Multi-GPU inference (Tensor parallelism)

For larger models, use multiple GPUs with tensor parallelism:

{{< code file="/unionai-examples/v2/user-guide/build-apps/sglang/sglang_multi_gpu.py" fragment=multi-gpu lang=python >}}

The tensor parallelism size (`--tp`) should match the number of GPUs specified in resources.

## Autoscaling

SGLang endpoints work well with autoscaling:

```python
sglang_app = SGLangAppEnvironment(
    name="autoscaling-sglang-app",
    model_hf_path="Qwen/Qwen3-0.6B",
    model_id="qwen3-0.6b",
    resources=flyte.Resources(cpu="4", memory="16Gi", gpu="L40s:1"),
    scaling=flyte.app.Scaling(
        replicas=(0, 1),  # Scale to zero when idle
        scaledown_after=600,  # 10 minutes idle before scaling down
    ),
    # ...
)
```

{{< variant union >}}
{{< markdown >}}

## Serving metrics

On Union-Managed clusters, the **Metrics** tab of an SGLang app's details page also charts these LLM serving metrics:

- **Time to First Token**: **P50**, **P90**, **P95**, and **Avg** lines, in milliseconds.
- **Time per Output Token**: **P50**, **P90**, **P95**, and **Avg** lines, in milliseconds.
- **Generated Tokens/sec**: summed across the app's replicas.

The charts cover the whole app, with no per-replica split. They appear for apps of type `SGLang`, which `SGLangAppEnvironment` sets. SGLang exports these metrics only when it runs with `--enable-metrics`. `SGLangAppEnvironment` in `flyteplugins-sglang` 2.12.1 or later adds that flag to the server arguments, unless you already pass it in `extra_args`. With `router=True`, the charts show data only if SGLang's router serves its workers' `sglang:*` metrics on the app's port.

{{< /markdown >}}
{{< /variant >}}

## Structured generation

SGLang is particularly well-suited for structured generation tasks. The deployed app supports standard OpenAI API calls, and you can use SGLang's advanced features through the API.

## Best practices

1. **Use prefetching**: Prefetch models for faster deployment and better reproducibility
2. **Enable streaming**: Use `stream_model=True` to reduce startup time and disk usage. With `--tp` above 1, streaming reads only per-rank sharded files, so set `stream_model=False` for an unsharded model (see [Model streaming](#model-streaming))
3. **Right-size GPUs**: Match GPU memory to model size
4. **Use tensor parallelism**: For large models, use multiple GPUs with `--tp`
5. **Set autoscaling**: Use appropriate idle TTL to balance cost and performance
6. **Configure memory**: Use `--mem-fraction-static` to control memory allocation
7. **Limit context length**: Use `--context-length` for smaller models to reduce memory usage

## Troubleshooting

**Model loading fails:**

- Verify GPU memory is sufficient for the model
- Check that the model path or HuggingFace path is correct
- Review container logs for detailed error messages

**Out of memory errors:**

- Reduce `--context-length`
- Lower `--mem-fraction-static`
- Use a smaller model or more GPUs

**Slow startup:**

- Enable `stream_model=True` for faster loading
- Prefetch models before deployment
- Use faster storage backends

## API reference

See the [SGLang API reference](../../../api-reference/integrations/sglang/_index) for full details.

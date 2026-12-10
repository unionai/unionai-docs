---
title: Prefetching models
description: Download and shard a HuggingFace model before an inference app starts.
icon: download
weight: 3
variants: +flyte +union
---

# Prefetching models

Prefetching allows you to download and prepare HuggingFace models (including sharding for multi-GPU inference) before
deploying [vLLM](./self-hosted-endpoints/vllm) or [SGLang](./self-hosted-endpoints/sglang) apps. This speeds up deployment and ensures models are ready when your app starts.

## Why prefetch?

Prefetching models provides several benefits:

- **Faster deployment**: Models are pre-downloaded, so apps start faster
- **Reproducibility**: Models are versioned and stored in Flyte's object store
- **Sharding support**: Pre-shard models for multi-GPU tensor parallelism
- **Cost efficiency**: Download once, use many times
- **Offline support**: Models are cached in your storage backend

## Basic prefetch

### Using Python SDK

{{< code file="/unionai-examples/v2/user-guide/serve-and-deploy-apps/prefetch_examples.py" fragment=basic-prefetch lang=python >}}

### Using CLI

```bash
flyte prefetch hf-model Qwen/Qwen3-0.6B
```

Wait for completion:

```bash
flyte prefetch hf-model Qwen/Qwen3-0.6B --wait
```

### Monitor progress

While a prefetch streams a model to your storage backend, the prefetch task writes a
**Progress** tab to its [report](../tasks/task-programming/reports) and flushes it to
the backend, as a [streaming report](../tasks/task-programming/reports#streaming-example)
does. The tab shows the files copied, the gigabytes copied out of the total, and the
throughput in MB/s. The task refreshes the tab when a file finishes copying, no more
often than every 30 seconds, and once more when the copy completes. The tab appears
with its first refresh, so on a large checkpoint it can take several minutes to show up.
The tab covers only the streaming copy: a prefetch that shards the
model doesn't show it, and a fallback download to the pod's disk doesn't update it.
Requires `flyte` 2.16.0 or later.

## Using prefetched models

Use the prefetched model in your vLLM or SGLang endpoint:

{{< code file="/unionai-examples/v2/user-guide/serve-and-deploy-apps/prefetch_examples.py" fragment=using-prefetched-models lang=python >}}

> [!TIP]
> You can also use prefetched models as parameters to your generic `[[AppEnvironment]]`s or `FastAPIAppEnvironment`s.

## Prefetch options

### Custom artifact name

{{< code file="/unionai-examples/v2/user-guide/serve-and-deploy-apps/prefetch_examples.py" fragment=custom-artifact-name lang=python >}}

### With HuggingFace token

If the model requires authentication:

{{< code file="/unionai-examples/v2/user-guide/serve-and-deploy-apps/prefetch_examples.py" fragment=hf-token lang=python >}}

The default value for `hf_token_key` is `HF_TOKEN`, where `HF_TOKEN` is the name of the Flyte secret containing your
HuggingFace token. If this secret doesn't exist, you can create a secret using the [flyte create secret CLI](../tasks/task-configuration/secrets).

Public models need no token at all. Pass `hf_token_key=None` to prefetch anonymously, and no secret is attached to the prefetch task.

### With resources

By default, the prefetch task uses minimal resources (2 CPUs, 8GB of memory, 50Gi of disk storage), using
filestreaming logic to move the model weights from HuggingFace to your storage backend directly.

In some cases, the HuggingFace model may not support filestreaming, in which case the prefetch task will fallback to
downloading the model weights to the task pod's disk storage first, then uploading them to your storage backend. In this
case, you can specify custom resources for the prefetch task to override the default resources.

{{< code file="/unionai-examples/v2/user-guide/serve-and-deploy-apps/prefetch_examples.py" fragment=with-resources lang=python >}}

## Sharding models for multi-GPU

### vLLM sharding

Shard a model for tensor parallelism:

{{< code file="/unionai-examples/v2/user-guide/serve-and-deploy-apps/prefetch_examples.py" fragment=vllm-sharding lang=python >}}

`flyte.prefetch.hf_model` shards models only with the `vllm` engine. The sharded
model is saved in vLLM's per-rank sharded-state format:
`model-rank-{rank}-part-{part}.safetensors` files, in place of the original
weight files. The vLLM plugin's streaming loader reads them when the app sets
`model_path`, keeps `stream_model=True` (the default), and runs with a
tensor-parallel size above 1. With a draft model configured, the plugin doesn't
stream, so it can't load a sharded model.

### Using shard config via CLI

You can also use a YAML file for sharding configuration to use with the
`flyte prefetch hf-model` CLI command:

```yaml
# shard_config.yaml
engine: vllm
args:
  tensor_parallel_size: 8
  dtype: auto
  trust_remote_code: true
```

Then run the CLI command:

```bash
flyte prefetch hf-model meta-llama/Llama-2-70b-hf \
    --shard-config shard_config.yaml \
    --gpu L40s:8 \
    --hf-token-key HF_TOKEN
```

## Using prefetched sharded models

After prefetching and sharding, serve the model in your app:

{{< code file="/unionai-examples/v2/user-guide/serve-and-deploy-apps/prefetch_examples.py" fragment=using-sharded-models lang=python >}}

## CLI options

Complete CLI usage:

```bash
flyte prefetch hf-model <repo> \
    --artifact-name <name> \
    --architecture <arch> \
    --task <task> \
    --modality text \
    --format safetensors \
    --model-type transformer \
    --short-description "Description" \
    --force 0 \
    --wait \
    --hf-token-key HF_TOKEN \
    --cpu 4 \
    --mem 16Gi \
    --disk 100Gi \
    --gpu L40s:4 \
    --shm auto \
    --raw-data-path s3://my-bucket/models \
    --shard-config shard_config.yaml
```

## Complete example

Here's a complete example of prefetching and using a model:

{{< code file="/unionai-examples/v2/user-guide/serve-and-deploy-apps/prefetch_examples.py" fragment=complete-example lang=python >}}

{{< variant union >}}
{{< markdown >}}

## Prefetched models are artifacts

A successful prefetch registers the weights as a versioned model artifact, with the
Hugging Face commit as its version and the repo README as its model card. For what
that means for the registry, how to retrieve a prefetched model by name or by source
repo, and how it appears in lineage, see
[Prefetch Hugging Face models](../artifacts/prefetch-models).

{{< /markdown >}}
{{< /variant >}}

## Best practices

1. **Prefetch before deployment**: Prefetch models before deploying apps for faster startup
2. **Version models**: Use meaningful artifact names to easily identify the model in object store paths
3. **Shard appropriately**: Shard models for the GPU configuration you'll use for inference
4. **Cache prefetched models**: Once prefetched, models are cached in your storage backend for faster serving

## Troubleshooting

**Prefetch fails:**

- Check HuggingFace token (if required)
- Verify model repo exists and is accessible
- Check resource availability
- Check the task report's [Progress tab](#monitor-progress) to see how far the streaming copy got before it stopped (the tab shows its last refresh, and the fallback download doesn't update it)
- Review prefetch task logs

**Sharding fails:**

- Ensure accelerator matches shard config
- Check GPU memory is sufficient
- Verify `tensor_parallel_size` matches GPU count
- Review prefetch task logs for sharding-related errors

**Model not found in app:**

- Verify RunOutput references correct run name
- Check that prefetch completed successfully
- Ensure model_path is set correctly
- Review app startup logs

---
title: Stream model weights
description: Load a model's safetensors weights from object storage onto the GPU inside a task, by streaming them or by downloading them once per node for vLLM.
weight: 6
variants: +flyte +union
icon: download
---

# Stream model weights

`flyte.extras.model_streamer` loads a model's safetensors weights from object storage tensor by tensor, inside a task.
Use it when a GPU task loads a large model, for example in an `alru_cache`d bootstrap on reusable containers (see [Batch inference](./batch-inference#combining-with-reusable-containers)).
The safetensors weights are not written to local disk, unless you give the vLLM `engine_args()` a `node_cache_dir` (see [Download once per node](#download-once-per-node)).
`load_hf_model()` and the vLLM `engine_args()` download every other file under the model's object-store prefix (config, tokenizer, and any non-safetensors files) to local disk.

Requires `flyte` 2.11.1 or later. The streamer needs `torch`, `load_hf_model()` also needs `transformers`, and the vLLM load format needs `vllm` and `flyteplugins-vllm` 2.11.1 or later.

## Model location

Every entry point takes `path`, the object-store prefix of a Hugging Face–style model directory, such as `s3://bucket/models/qwen2.5-7b`.
The prefix holds the `*.safetensors` files, optionally a `model.safetensors.index.json`, and the config and tokenizer files.
To copy a Hub model there, use `flyte.prefetch.hf_model()` (see [Prefetching models](./prefetching-models)).
A task that takes the model as a `flyte.io.Dir` passes `model.path`.

A local filesystem path, with or without `file://`, is not supported.

## Load a Hugging Face model

`flyte.extras.model_streamer.load_hf_model()` is async. It builds a `transformers` model with its parameters on the `meta` device, then streams each weight onto `device` as it arrives.
It returns the model in eval mode and the local directory holding the config and tokenizer files, so you can load the tokenizer with `AutoTokenizer.from_pretrained(local_dir)`.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `path` | | Object-store prefix of the model. |
| `device` | `"cuda"` | Device the weights are placed on. |
| `dtype` | `None` | Casts floating-point weights. `None` keeps the checkpoint's dtype. |
| `model_class` | `AutoModelForCausalLM` | Any `Auto*` class or concrete `PreTrainedModel` subclass. |
| `local_dir` | A new temporary directory | Where the config and tokenizer files are downloaded. |
| `trust_remote_code` | `False` | Passed to `transformers`. |
| `chunk_size`, `max_concurrency` | 16 MiB, 32 | Byte-range size and number of ranges fetched in parallel. Set `FLYTE_MODEL_LOADER_CHUNK_SIZE` and `FLYTE_MODEL_LOADER_MAX_CONCURRENCY` in the environment to change the defaults. |

Checkpoint tensors that the model has no parameter for are logged and ignored. A parameter that no tensor fills raises `KeyError`.

{{< variant flyte >}}
{{< markdown >}}
> [!NOTE]
> [Reusable containers](../tasks/task-configuration/reusable-containers) need a Union backend. On open-source Flyte, remove `reusable` and `unionai-reuse` from this example and the vLLM example below. The streaming calls work the same, but each task execution loads the model again.
{{< /markdown >}}
{{< /variant >}}

This task embeds text on a reusable GPU container, and `alru_cache` loads the model once per container:

{{< code file="/unionai-examples/v2/user-guide/inference/stream-model-weights/load_hf_model.py" fragment="load" lang="python" >}}

## Stream into any module

`ModelStreamer(path, chunk_size=None, max_concurrency=None)` is the streamer underneath, for models that are not `transformers` models.
It uses the same `chunk_size` and `max_concurrency` defaults as `load_hf_model()`.

- `stream(device=None, dtype=None)`: an async iterator of `(name, tensor)` pairs, in the order the tensors finish downloading. With `device`, each tensor is moved there as it arrives. With `dtype`, floating-point tensors are cast.
- `stream_sync(device=None, dtype=None)`: the same, as a regular iterator. It works from any thread, including one with a running event loop.
- `state_dict(device=None, dtype=None)`: collects every tensor into a dict.
- `load_into(module, device=None, dtype=None, strict=True, key_mapping=None)`: streams the weights into a module's parameters and buffers, replacing each entry as it arrives. Build the module with `with empty_weights():` so its parameters are on `meta` and never allocated twice. Then pass `device`: a `meta` entry with no `device` raises `ValueError`. After the stream ends, `load_into()` calls the module's `tie_weights()` if it has one. With `strict=True`, a parameter left on `meta` or an unmatched checkpoint tensor raises `KeyError`. With `strict=False`, it returns a `LoadResult` listing `missing_keys` and `unexpected_keys`.
- `download_metadata(local_dir)`: downloads everything under the prefix except the `*.safetensors` files.

This task streams a checkpoint into a PyTorch module:

{{< code file="/unionai-examples/v2/user-guide/inference/stream-model-weights/load_into.py" fragment="load-into" lang="python" >}}

## Load weights into vLLM

`flyteplugins-vllm` registers a vLLM load format, `flyte-streaming`, through vLLM's `vllm.general_plugins` entry point.
`flyteplugins.vllm.model_streamer.engine_args(path)` downloads the non-safetensors files under `path` and returns the `LLM` keyword arguments that select the load format: `model`, `load_format`, and `model_loader_extra_config`.
Pass any other engine arguments alongside them.
It takes the same `local_dir`, `chunk_size`, and `max_concurrency` arguments as `load_hf_model()`.

In an async task, build the engine off the event loop, for example `await asyncio.to_thread(LLM, **args, max_model_len=4096)`, because `LLM()` blocks for the whole load.

This task builds the engine once per reusable container and shares it between calls:

{{< code file="/unionai-examples/v2/user-guide/inference/stream-model-weights/vllm_task.py" fragment="vllm" lang="python" >}}

`engine_args()` also sets `VLLM_WORKER_MULTIPROC_METHOD=spawn` unless it is already set. Keep it at `spawn`.
obstore's runtime does not survive `fork()`, and vLLM forks its engine-core process by default.
`ModelStreamer` detects a process forked from one that has already streamed or downloaded metadata and raises `RuntimeError` instead of hanging on the first read.

### Download once per node

With tensor parallelism, every rank streams the whole checkpoint and keeps only its own shard, so a node with eight ranks reads the checkpoint from object storage eight times.
For a large checkpoint, or several ranks on one node, pass `node_cache_dir` to `engine_args()`. Requires `flyteplugins-vllm` 2.16.0 or later.

With `node_cache_dir`, the weights are not streamed:

- `engine_args()` downloads the whole checkpoint, safetensors files included, into the directory before the engine starts, and returns `model` set to the directory and `load_format="auto"`. vLLM loads it with its default loader, and every rank reads its shard from the local files. `local_dir` is not used.
- The download runs 256 reads of 16 MiB in parallel by default, about 4 GiB of memory. `chunk_size` and `max_concurrency` override these defaults.
- Engines that mount the same directory, such as several engines in one pod, can share it: the first one downloads and the others wait for it. A later engine, or a container restarted in the same pod, finds the completed copy and skips the download.
- A directory that already holds a different checkpoint raises `ValueError`. Use a separate `node_cache_dir` for each checkpoint.
- Before downloading, `engine_args()` removes the `*.safetensors` and index files and the `.flyte-download-*` staging folders that a download that stopped partway left behind.

The directory must hold the whole checkpoint and be visible to every rank, so `node_cache_dir` is for engines on a single node.
Put it on a memory-backed volume (an `emptyDir` with `medium: Memory`, which counts toward the pod's memory) or a fast local disk, because every rank reads from it.
On an `emptyDir` volume, the copy lasts as long as the pod.

## Gotchas

- A prefix with no `*.safetensors` files raises `ValueError: No files found matching pattern: *.safetensors`.
- Weights in other formats under the prefix, such as `pytorch_model.bin` or an `original/*.pth` directory, are downloaded to local disk with the config and tokenizer. Keep weights in other formats out of the prefix.

## Related pages

To serve a model behind an endpoint instead of loading it inside a task, use `stream_model=True` on a [vLLM endpoint](./self-hosted-endpoints/vllm#model-streaming) or an [SGLang endpoint](./self-hosted-endpoints/sglang#model-streaming).

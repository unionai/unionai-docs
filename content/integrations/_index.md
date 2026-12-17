---
title: Integrations
description: Plugins and connectors that extend Flyte to specialized compute, data systems, agent frameworks, and observability backends.
icon: plugin
weight: 4
variants: +flyte +union
top_menu: true
---

# Integrations

Flyte 2 is designed to be extensible by default. While the core platform covers the most common orchestration needs, many production workloads require specialized infrastructure, external services or execution semantics that go beyond the core runtime.

Flyte 2 exposes these capabilities through integrations.

Under the hood, integrations are implemented using Flyte 2's plugin system, which provides a consistent way to extend the platform without modifying core execution logic.

An integration allows you to declaratively enable new capabilities such as distributed compute frameworks or third-party services without manually managing infrastructure. You specify what you need, and Flyte takes care of how it is provisioned, used and cleaned up.

This page covers:

- The types of integrations Flyte 2 supports today
- How integrations fit into Flyte 2's execution model
- How to use integrations in your tasks
- The integrations available out of the box

If you need functionality that doesn't exist yet, Flyte 2's plugin system is intentionally open-ended. You can build and register your own integrations using the same architecture described here.

## Integration categories

Flyte 2 integrations fall into the following categories:

1. **Distributed compute**: Provision transient compute clusters to run tasks across multiple nodes, with automatic lifecycle management.
2. **Agentic AI**: Support for various common aspects of agentic AI applications.
3. **Software development tools**: Receive webhooks from GitHub, Slack, Linear, ClickUp, Jira, and GitLab, and launch runs from them.
4. **Configuration**: Compose and pass hierarchical configuration objects between tasks, with type-safe schemas and CLI/YAML composition.
5. **Data transformation**: Run data transformation tools as Flyte tasks and capture their results.
6. **Pipeline frameworks**: Run pipelines written for other workflow systems on Flyte, with each pipeline step as a Flyte action.
7. **Experiment tracking**: Integrate with experiment tracking platforms for logging metrics, parameters, and artifacts.
8. **Data validation**: Enforce schema contracts on dataframes flowing between tasks, with automatic validation reports.
9. **Data types**: Add native support for additional file and dataframe types as task inputs and outputs.
10. **Connectors**: Stateless, long-running services that receive execution requests via gRPC and then submit work to external (or internal) systems.
11. **LLM Serving**: Deploy and serve large language models with an OpenAI-compatible API.
12. **Notebook execution**: Run parameterized Jupyter notebooks as typed Flyte tasks with cell-level reports.
13. **Observability**: Export task and agent telemetry to external tracing and observability backends.
14. **Profiling**: Profile GPU tasks and get the results back in the task's report.

## Distributed compute

Distributed compute integrations allow tasks to run on dynamically provisioned clusters. These clusters are created just-in-time, scoped to the task execution and torn down automatically when the task completes.

This enables large-scale parallelism without requiring users to operate or maintain long-running infrastructure.

### Supported distributed compute integrations

| Plugin                      | Description                                      | Common use cases                                       |
| --------------------------- | ------------------------------------------------ | ------------------------------------------------------ |
| [Ray](./ray/_index)         | Provisions Ray clusters via KubeRay              | Distributed Python, ML training, hyperparameter tuning |
| [Spark](./spark/_index)     | Provisions Spark clusters via Spark Operator     | Large-scale data processing, ETL pipelines             |
| [Dask](./dask/_index)       | Provisions Dask clusters via Dask Operator       | Parallel Python workloads, dataframe operations        |
| [PyTorch](./pytorch/_index) | Distributed PyTorch training with elastic launch | Single-node and multi-node training                    |

Each plugin encapsulates:

- Cluster provisioning
- Resource configuration
- Networking and service discovery
- Lifecycle management and teardown

From the task author's perspective, these details are abstracted away.

{{< variant union >}}
{{< markdown >}}
To run a GPU task on whichever of several GKE clusters gets the capacity first, see [AutoPlace](./autoplace/_index).
{{< /markdown >}}
{{< /variant >}}

### How the plugin system works

At a high level, Flyte 2's distributed compute plugin architecture follows a simple and consistent pattern.

#### 1. Registration

Each plugin registers itself with Flyte 2's core plugin registry:

- **`TaskPluginRegistry`**: The central registry for all distributed compute plugins
- Each plugin declares:
  - Its configuration schema
  - How that configuration maps to execution behavior

This registration step makes the plugin discoverable by the runtime.

#### 2. Task environments and plugin configuration

Integrations are activated through a `TaskEnvironment`.

A `TaskEnvironment` bundles:

- A container image
- Execution settings
- A plugin configuration object enabled with `plugin_config`

The plugin configuration describes _what_ infrastructure or integration the task requires.

#### 3. Automatic provisioning and execution

When a task associated with a `TaskEnvironment` runs:

1. Flyte inspects the environment's plugin configuration
2. The plugin provisions the required infrastructure or integration
3. The task executes with access to that capability
4. Flyte cleans up all transient resources after completion

### Example: Using the Dask plugin

Below is a complete example showing how a task gains access to a Dask cluster simply by running inside an environment configured with the Dask plugin.

```python
from flyteplugins.dask import Dask, WorkerGroup
import flyte

# Define the Dask cluster configuration
dask_config = Dask(
    workers=WorkerGroup(number_of_workers=4)
)

# Create a task environment that enables Dask
env = flyte.TaskEnvironment(
    name="dask_env",
    plugin_config=dask_config,
    image=image,
)

# Any task in this environment has access to the Dask cluster
@env.task
async def process_data(data: list) -> list:
    from distributed import Client

    client = Client()  # Automatically connects to the provisioned cluster
    futures = client.map(transform, data)
    return client.gather(futures)
```

When `process_data` executes, Flyte performs the following steps:

1. Provisions a Dask cluster with 4 workers
2. Executes the task with network access to the cluster
3. Tears down the cluster once the task completes

No cluster management logic appears in the task code. The task only expresses intent.

### Key design principle

All distributed compute integrations follow the same mental model:

- You declare the required capability via configuration
- You attach that configuration to a task environment
- Tasks decorated with that environment automatically gain access to the capability

This makes it easy to swap execution backends or introduce distributed compute incrementally without rewriting workflows.

## Agentic AI

Agentic AI integrations let you run agents written in a third-party framework as durable Flyte tasks. You keep the framework's own idioms; Flyte supplies the runtime underneath, so tool calls become containerized child actions with their own resources, retries and caching, completed model turns replay instead of re-billing, and conversations persist across runs.

### Supported agentic AI integrations

| Plugin                              | Description                                                                                                              | Common use cases                                 |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------ |
| [Agent frameworks](./agents/_index) | Adapters for ten agent SDKs, including OpenAI, Claude, Google ADK, Mistral, LangChain, LangGraph, CrewAI and Pydantic AI | Durable agents, tools as tasks, cross-run memory |
| [Code generation](./codegen/_index) | LLM-driven code generation with automatic testing in sandboxes                                                           | Data processing, ETL, analysis pipelines         |
| [TypeSafe AI](./typesafe-ai/_index)  | Typed, confidence-scored answers from a System One model, as task inputs and outputs                                     | Model-based I/O guards, intent routing, typed agent control flow |

## Software development tools

Software development tool integrations launch Flyte runs from events in GitHub, Slack, Linear, ClickUp, Jira, and GitLab, such as a pull request opening or a ticket changing status. One app receives webhooks from any combination of these products, verifies each delivery, and launches one run per event. The receiver ships with Flyte in `flyte.extras.webhooks`; each package adds support for one product.

### Supported software development tool integrations

| Plugin | Description | Common use cases |
| ------ | ----------- | ---------------- |
| [GitHub](./software-development-tools/github) | Webhooks, human review gates, and GitHub App installation tokens | PR triage, gated merges and releases, coding agents |
| [Slack](./software-development-tools/slack) | Events, interactivity and slash commands in; messages and button approvals out | ChatOps, deploy approvals, run notifications |
| [Linear](./software-development-tools/linear) | Issue, comment, and project webhooks | Issue triage, backlog automation |
| [ClickUp](./software-development-tools/clickup) | Task, list, and goal webhooks | Ticket automation, status-driven workflows |
| [Jira](./software-development-tools/jira) | Jira Cloud webhooks, authenticated with a shared token | Issue triage, release bookkeeping |
| [GitLab](./software-development-tools/gitlab) | Merge request, issue, comment, push, pipeline, release, and deployment webhooks, authenticated with a shared token | Merge request triage, pipeline and deployment follow-up |

See [Software development tools](./software-development-tools/_index) for the shared event model, launch-once semantics, and scoping, and the [Software development lifecycle](../user-guide/project-patterns/software-development-lifecycle/_index) guide for what to build on top.

## Data transformation

Data transformation integrations let you run transformation tools as Flyte tasks, compose them with Python tasks, and capture task reports and typed outputs.

### Supported data transformation integrations

| Plugin                  | Description                       | Common use cases                                      |
| ----------------------- | --------------------------------- | ----------------------------------------------------- |
| [dbt](./dbt/_index)     | Run dbt CLI invocations as tasks  | Analytics engineering, data quality checks, reporting |

## Pipeline frameworks

Pipeline framework integrations run pipelines written for another workflow system inside a Flyte task, with each step of the pipeline running as its own Flyte action.

### Supported pipeline framework integrations

| Plugin                        | Description                                                    | Common use cases                                       |
| ----------------------------- | -------------------------------------------------------------- | ------------------------------------------------------ |
| [Nextflow](./nextflow/_index) | Run Nextflow pipelines, with every Nextflow task as a Flyte action | nf-core pipelines, bioinformatics, genomics workflows |

## Experiment tracking

Experiment tracking integrations let you log metrics, parameters, and artifacts to external tracking platforms during Flyte task execution.

### Supported experiment tracking integrations

| Plugin                               | Description                  | Common use cases                                 |
| ------------------------------------ | ---------------------------- | ------------------------------------------------ |
| [MLflow](./mlflow/_index)            | MLflow experiment tracking   | Experiment tracking, autologging, model registry |
| [Weights and Biases](./wandb/_index) | Weights & Biases integration | Experiment tracking and hyperparameter tuning    |

## Configuration

Configuration integrations let you compose and pass hierarchical configuration objects between Flyte tasks, with type-safe schemas and CLI/YAML composition.

### Supported configuration integrations

| Plugin                          | Description                                                       | Common use cases                                                                  |
| ------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [OmegaConf](./omegaconf/_index) | `DictConfig` / `ListConfig` as native task input and output types | Passing composed configs between tasks, structured configs, YAML-driven pipelines |
| [Hydra](./hydra/_index)         | Hydra config composition and sweep submission for Flyte tasks     | YAML-driven experiment composition, grid and Bayesian sweeps, hardware presets    |

## Data validation

Data validation integrations enforce schema contracts on the dataframes flowing between tasks. They validate data at task boundaries, catch type and constraint violations early, and produce HTML reports visible in the Flyte UI.

### Supported data validation integrations

| Plugin                      | Description                                                | Common use cases                                            |
| --------------------------- | ---------------------------------------------------------- | ----------------------------------------------------------- |
| [Pandera](./pandera/_index) | Validates dataframes with pandera `DataFrameModel` schemas | Schema enforcement, data quality checks, validation reports |

## Data types

Data type integrations add native support for additional file and dataframe types as task inputs and outputs. They register typed encoders and decoders with Flyte's type engine, so you can annotate task signatures with the type directly and let Flyte handle serialization.

### Supported data type integrations

| Plugin                    | Description                                                  | Common use cases                                            |
| ------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------- |
| [Hugging Face](./huggingface/_index) | `datasets.Dataset` / `datasets.IterableDataset` support, plus Hub datasets by reference | Training data from the Hub, tokenized dataset handoff, streamed evaluation |
| [JSONL](./jsonl/_index)   | Typed `JsonlFile` / `JsonlDir` for streaming JSON Lines data | LLM dataset pipelines, event logs, large line-delimited I/O |
| [Lance](./lance/_index)   | `lance.LanceDataset` as a streaming, multimodal dataframe format | Shuffled training data, vector search, point lookups     |
| [Polars](./polars/_index) | Native `pl.DataFrame` / `pl.LazyFrame` support via Parquet   | High-performance dataframe ETL, feature engineering         |

## Connectors

Connectors are stateless, long-running services that receive execution requests via gRPC and then submit work to external (or internal) systems. Each connector runs as its own Kubernetes deployment, and is triggered when a Flyte task of the matching type is executed.

Although they normally run inside the data plane, you can also run connectors locally as long as the required secrets/credentials are present locally. This is useful because connectors are just Python services that can be spawned in-process.

Connectors are designed to scale horizontally and reduce load on the core Flyte backend because they execute _outside_ the core system. This decoupling makes connectors efficient, resilient, and easy to iterate on. You can even test them locally without modifying backend configuration, which reduces friction during development.

### Supported connectors

| Connector                         | Description                                 | Common use cases                         |
| --------------------------------- | ------------------------------------------- | ---------------------------------------- |
| [Snowflake](./snowflake/_index)   | Run SQL queries on Snowflake asynchronously | Data warehousing, ETL, analytics queries |
| [BigQuery](./bigquery/_index)     | Run SQL queries on Google BigQuery          | Data warehousing, ETL, analytics queries |
| [Databricks](./databricks/_index) | Run PySpark jobs on Databricks clusters     | Large-scale data processing, Spark ETL   |
| [Slurm](./slurm/_index)           | Run tasks as jobs on an existing Slurm cluster | HPC and GPU model training on Slurm-managed clusters |

### Creating a new connector

If none of the existing connectors meet your needs, you can build your own.

> [!NOTE]
> Connectors communicate via Protobuf, so in theory they can be implemented in any language.
> Today, only **Python** connectors are supported.

### Async connector interface

To implement a new async connector, extend `AsyncConnector` and implement the following methods, all of which must be idempotent:

| Method     | Purpose                                                     |
| ---------- | ----------------------------------------------------------- |
| `create`   | Launch the external job (via REST, gRPC, SDK, or other API) |
| `get`      | Fetch current job state (return job status or output)       |
| `delete`   | Delete / cancel the external job                            |
| `get_logs` | Stream paginated log lines to the Flyte UI                  |

To test the connector locally, the connector task should inherit from
[AsyncConnectorExecutorMixin](https://github.com/flyteorg/flyte-sdk/blob/1d49299294cd5e15385fe8c48089b3454b7a4cd1/src/flyte/connectors/_connector.py#L206). This mixin simulates how the Flyte 2 system executes asynchronous connector tasks, making it easier to validate your connector implementation before deploying it.

### Example: Batch job connector

The following example implements a connector that simulates submitting and polling an external batch job. Replace the mock logic with real API calls for your use case.

**Connector** (`my_connector/connector.py`):

{{< code file="/unionai-examples/v2/integrations/connectors/batch_job/connector.py" lang=python >}}

**Task plugin** (`my_connector/task.py`):

{{< code file="/unionai-examples/v2/integrations/connectors/batch_job/task.py" lang=python >}}

**Usage**:

```python
import flyte
from my_connector.task import BatchJobConfig, BatchJobTask

batch_job = BatchJobTask(
    name="my_batch_job",
    plugin_config=BatchJobConfig(timeout_seconds=60),
    inputs={"name": str},
    outputs={"result": str},
)

flyte.TaskEnvironment.from_task("batch-job-env", batch_job)
```

### Connector-level secrets

If your connector needs credentials (API keys, tokens) shared across all tasks, pass them as environment variables into the connector process.

{{< variant union >}}
{{< markdown >}}
Add secrets to `ConnectorEnvironment`:

```python
connector = flyte.app.ConnectorEnvironment(
    name="batch-job-connector",
    image=image,
    include=["my_connector"],
    secrets=[flyte.Secret(key="MY_API_KEY")],
)
```

{{< /markdown >}}
{{< /variant >}}

{{< variant flyte >}}
{{< markdown >}}
Set environment variables on the connector Kubernetes deployment:

```bash
kubectl set env deployment/<connector-deployment> MY_API_KEY=<value> -n <flyte-namespace>
```

{{< /markdown >}}
{{< /variant >}}

Inside the connector, read the secret from the environment:

```python
import os

api_key = os.environ["MY_API_KEY"]
```

See [Secrets](../user-guide/tasks/task-configuration/secrets) for how to store and manage secrets.

### Deploy a custom connector

{{< variant union >}}
{{< markdown >}}
Deploy your connector as a long-running service using `flyte.app.ConnectorEnvironment`. Union handles building the image, pushing it, and keeping the service running: no manual Kubernetes configuration required.

See the **Connector app** guide (`user-guide/build-apps/connector-app`) for a complete walkthrough.
{{< /markdown >}}
{{< /variant >}}

{{< variant flyte >}}
{{< markdown >}}
Deploying a connector requires two steps: building a Docker image that contains your connector code and then patching the connector Kubernetes deployment to use it. The connector deployment exists only if your Flyte Helm chart includes the `flyteconnector` subchart and it is enabled: `flyte-binary` deploys it unless you set `flyteconnector.enabled: false`, and `flyte-core` deploys it only if you set `flyteconnector.enabled: true` in your Helm values.

**Step 1: Build the connector image**

```python
import asyncio
from flyte import Image
from flyte.extend import ImageBuildEngine


async def build_connector_image(registry: str, name: str, builder: str = "local"):
    image = Image.from_debian_base(
        registry=registry, name=name
    ).with_pip_packages("flyte[connector]", "my-connector-package")
    await ImageBuildEngine.build(image, builder=builder)


if __name__ == "__main__":
    asyncio.run(
        build_connector_image(
            registry="<YOUR_REGISTRY>", name="my-connector", builder="local"
        )
    )
```

**Step 2: Override the connector deployment image**

Once the image is pushed, patch the connector Kubernetes deployment to use it:

```bash
kubectl set image deployment/<connector-deployment-name> \
    flyteconnector=<YOUR_REGISTRY>/my-connector:<TAG> \
    -n <flyte-namespace>
```

Replace `<connector-deployment-name>` with the name of your connector deployment (`flyteconnector` by default), and `<flyte-namespace>` with the namespace where Flyte is installed (typically `flyte`).
{{< /markdown >}}
{{< /variant >}}

## LLM serving

LLM serving integrations let you deploy and serve large language models as Flyte apps with an OpenAI-compatible API. They handle model loading, GPU management, and autoscaling.

### Supported LLM serving integrations

| Plugin                                                          | Description                                         | Common use cases             |
| --------------------------------------------------------------- | --------------------------------------------------- | ---------------------------- |
| [llama.cpp](./llamacpp/_index) | Serve quantized GGUF models with llama-server, on GPU or CPU | Quantized models, CPU-only serving, models larger than VRAM |
| [oMLX](../user-guide/inference/self-hosted-endpoints/omlx) | Serve MLX models with oMLX on a Mac's Apple Silicon GPU, from a devbox | Local LLM serving on a Mac |
| [SGLang](../user-guide/inference/self-hosted-endpoints/sglang) | Deploy models with SGLang's high-throughput runtime | LLM inference, model serving |
| [vLLM](../user-guide/inference/self-hosted-endpoints/vllm)     | Deploy models with vLLM's PagedAttention engine     | LLM inference, model serving |

For full setup instructions including multi-GPU deployment, model prefetching, and autoscaling, see the [SGLang endpoint](../user-guide/inference/self-hosted-endpoints/sglang) and [vLLM endpoint](../user-guide/inference/self-hosted-endpoints/vllm) pages. To serve a model on a Mac, see the [oMLX endpoint](../user-guide/inference/self-hosted-endpoints/omlx) page.

To call a hosted model API such as Fireworks, OpenAI, or Anthropic instead of serving a model yourself, see [Providers](../user-guide/inference/providers/_index).

## Notebook execution

Notebook execution integrations let you run Jupyter notebooks as first-class Flyte tasks with typed inputs and outputs, HTML reports surfaced in the Flyte UI, and the ability to call other Flyte tasks from within the notebook.

### Supported notebook execution integrations

| Plugin                          | Description                                                                                | Common use cases                                                                                     |
| ------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| [Papermill](./papermill/_index) | Parameterize and execute `.ipynb` files via [papermill](https://papermill.readthedocs.io/) | Productionizing exploratory notebooks, cell-by-cell HTML reports, notebook-driven analysis pipelines |

## Observability

Observability integrations export telemetry from a Flyte run to an external backend. They understand that a durable run is several processes over time, so a run that crashes and resumes arrives as one trace rather than several, and steps replayed from the durable log are still recorded.

### Supported observability integrations

| Plugin                                                              | Description                                                                                 | Common use cases                                                     |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| [OpenTelemetry](./opentelemetry/_index)                             | Records tasks and traced steps as OpenTelemetry spans and exports them over OTLP            | Distributed tracing, debugging cross-service latency, durable traces |
| [Grafana Agent Observability](./grafana-agent-observability/_index) | Sends agent generations, tool calls, token usage, and cost to Grafana, grouped by Flyte run | LLM cost tracking, prompt iteration, agent debugging                 |

Both carry trace context across task boundaries using Flyte's [custom context](../user-guide/tasks/task-programming/custom-context) primitive, so a run submitted from inside a caller's span joins that caller's trace.

## Profiling

Profiling integrations run a task under a profiler and attach the results to the run.

### Supported profiling integrations

| Plugin                                  | Description                                                              | Common use cases                                                    |
| --------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| [NVIDIA Nsight Systems](./nsight/_index) | Runs a task under `nsys` and adds a GPU report and a downloadable trace | Finding slow CUDA kernels, data-loading stalls, distributed training bottlenecks |

{{< subpage-cards >}}

---
title: Serving app
description: Connect a serving app to a pipeline so it can display results and take input.
icon: window
weight: 4
variants: +flyte +union
---

# Serving app

The final piece is a serving application that displays generated reports and
provides an interactive interface. This demonstrates how to connect apps to
pipeline outputs using `RunOutput`.

## App environment configuration

The `AppEnvironment` defines how the Streamlit application runs and connects to
the batch report pipeline:

{{< code file="/unionai-examples/v2/user-guide/advanced-project/serve.py" lang="python" fragment="app-env" >}}

### Key configuration

| Setting | Purpose |
|---------|---------|
| `args` | Command to run the Streamlit app |
| `port` | Port the app listens on |
| `parameters` | Inputs to the app, including pipeline connections |
| `include` | Additional files to bundle with the app |

### Connecting to pipeline output with RunOutput

The `RunOutput` parameter connects the app to the batch pipeline's output:

```python
Parameter(
    name="reports",
    value=RunOutput(
        task_name="driver.report_batch_pipeline",
        type="directory",
    ),
    download=True,
    env_var="REPORTS_PATH",
)
```

This configuration tells {{< key product_name >}} to:

1. **Find the latest successful run** of `report_batch_pipeline` in the `driver` environment when you deploy the app
2. **Download the output** to local storage (`download=True`)
3. **Set an environment variable** with the path (`REPORTS_PATH`)

> [!WARNING] Deploying this example fails
> A `RunOutput` must resolve to a single string, `File`, or `Dir`. `report_batch_pipeline`
> returns `list[Dir]`, so with the example as written, `flyte.serve` fails with
> a `flyte.errors.DeploymentError` whose message ends
> `Materialized value must be a string, file, directory or app endpoint, found <class 'list'>`,
> even after a successful pipeline run. The app never gets a directory of reports.

## The Streamlit application

The app is written to list and display every report directory under `REPORTS_PATH`:

{{< code file="/unionai-examples/v2/user-guide/advanced-project/app.py" lang="python" fragment="load-reports" >}}

### Displaying multiple reports

The app provides a sidebar for selecting between reports when multiple are available:

{{< code file="/unionai-examples/v2/user-guide/advanced-project/app.py" lang="python" fragment="display-reports" >}}

Features:

- **Report selector**: Sidebar navigation when multiple reports exist
- **Executive summary**: Expandable section with key takeaways
- **Tabbed views**: Switch between Markdown and HTML preview
- **Download buttons**: Export in any format

### Generation instructions

The app includes instructions for generating new reports:

{{< code file="/unionai-examples/v2/user-guide/advanced-project/app.py" lang="python" fragment="generation-ui" >}}

## Deploying the app

To deploy the report generator application:

{{< code file="/unionai-examples/v2/user-guide/advanced-project/serve.py" lang="python" fragment="main" >}}

```bash
uv run serve.py
```

The deployment process:

1. Builds the container image from the `Image` spec: a Debian base with Python 3.12, the `flyte` package, and Streamlit, but no app code
2. Packages the app code (`app.py`, listed in `include`) into a separate code bundle and uploads it
3. Resolves `RunOutput` to the latest pipeline output (with this example, deployment fails at this step; see the warning above)
4. Deploys the app to {{< key product_name >}}
5. Returns the app URL

## Workflow: Generate then view

The typical workflow is:

1. **Run the batch pipeline** to generate reports:

   ```bash
   uv run generate.py
   ```

2. **Deploy the app**, or deploy it again if it's already running, to view results:

   ```bash
   uv run serve.py
   ```

3. **Access the app** at the provided URL and browse all generated reports (with the example as written, step 2 fails; see the warning above)

Each deployment picks up the latest successful pipeline run, so after you generate a new
batch, deploy the app again to see the most recent results. With the example as written,
every deployment fails at that run's output; see the warning above.

## Pick up new runs with RunOutput

`RunOutput` resolves when you deploy the app. The deployment stores the path of the
latest successful batch pipeline output, and restarting the app reuses it. To pick up a
newer run, deploy the app again.

For real-time updates without redeployment, you could:

1. Poll for new runs using the Flyte API
2. Implement a webhook that triggers app refresh
3. Use a database to track run status

## Complete example structure

Here's the full project structure:

```
advanced-project/
├── generate.py    # Main pipeline with agentic refinement
├── prompts.py     # System prompts and Pydantic models
├── serve.py       # App deployment configuration
└── app.py         # Streamlit user interface
```

## Running the complete example

1. **Set up the secret**:

   ```bash
   flyte create secret openai-api-key
   ```

2. **Run the pipeline**:

   ```bash
   cd /path/to/unionai-examples/v2/user-guide/advanced-project
   uv run generate.py
   ```

3. **Deploy the app**:

   ```bash
   uv run serve.py
   ```

4. **Open the app URL** and view your generated report (with the example as written, step 3 fails; see the warning above)

## Summary

This example demonstrated:

| Feature | What it does |
|---------|--------------|
| `ReusePolicy` | Keeps containers warm for high-throughput batch processing |
| `@flyte.trace` | Checkpoints LLM calls for recovery and observability |
| `RetryStrategy` | Handles transient API failures gracefully |
| `flyte.group` | Organizes parallel batches and iterations in the UI |
| `asyncio.gather` | Fans out to process multiple topics concurrently |
| Pydantic models | Structured LLM outputs |
| `AppEnvironment` | Deploys interactive Streamlit apps |
| `RunOutput` | Connects apps to pipeline outputs |

These patterns form the foundation for building production-grade AI workflows
that are resilient, observable, and cost-efficient at scale.

---
title: Interact with runs and actions
description: Inspect, wait on, and act against a run and the actions inside it.
icon: list-check
weight: 2
variants: +flyte +union
mermaid: true
---

# Interact with runs and actions

When a task is launched, the resulting execution is called a **run**.
Because tasks typically call other tasks, a run will almost always involve multiple sub-task executions. Each such execution is called an **action**.

Through the Flyte SDK and CLI, you can interact with the run and its actions to monitor progress, retrieve results, and access data. This section explains how to work with runs and actions programmatically and through the CLI.

## Understanding runs and actions

Runs are not declared explicitly in the code of the entry point task.
Instead, they are simply a result of the task being invoked in a specific way:

* User with `flyte run`
* User via the UI
* Other code calling `flyte.run()`
* [Trigger](../../triggers/_index)

When a task is invoked in one of these ways, it creates a run to represent the execution of that task and all its nested tasks, considered together.
Each task execution within that run is represented by an **action**.
The entry point task execution is represented by the main action (usually called `a0`), and then every nested call of one task from another creates an additional action.

```mermaid
graph TD
    A[Run] --> B[Main action a0 - Task A]
    B --> C[Nested action - Task B]
    B --> D[Nested action - Task C]
    D --> E[Deeply nested action - Task D]
```

Because what constitutes a run depends only on how a task is invoked, the same task can execute as a deeply nested action in one run and the main action in another run.
Unlike Flyte 1, there is no explicit `@workflow` construct in Flyte 2; instead, "workflows" are defined implicitly by the structure of task composition and the entry point chosen at runtime.

> [!NOTE]
> Despite there being no explicit `@workflow` decorator, you'll often see the assemblage of tasks referred to as a "workflow" in documentation and discussions. The top-most task in a run is sometimes referred to as the "parent", "driver", or "entry point" task of the "workflow".
> In these docs we will sometime use "workflow" informally to refer to the collection of tasks (considered statically) involved in a run.

### Key concepts

- **Attempts**: Each action can have multiple attempts due to retries. Retries occur for two reasons:
  - User retries, set with `retries` on the task, after a failure of the task itself
  - System retries, which the platform runs on its own after an infrastructure failure

  {{< variant union >}}{{< markdown >}}Each retry of either kind starts a new attempt, and each kind has its own limit. See [User and system failures](../task-configuration/retries-and-timeouts#user-and-system-failures).{{< /markdown >}}{{< /variant >}}
  {{< variant flyte >}}{{< markdown >}}A user-configured retry starts a new attempt. A system retry relaunches the current attempt in place, so it doesn't add an attempt.{{< /markdown >}}{{< /variant >}}

- **Phases**: Both runs and actions progress through phases (e.g., QUEUED, RUNNING, SUCCEEDED, FAILED) until reaching a terminal state

- **Durability**: Flyte is a durable execution engine, so every input, output, failure, and attempt is recorded for each action. All data is persisted, allowing you to retrieve information about runs and actions even after completion

## Working with runs

Runs are created when you execute tasks using `flyte run` or `flyte.run()`. For details on running tasks, see [how task run works](./how-task-run-works). To learn about running previously deployed remote tasks, see [remote tasks](../task-programming/remote-tasks).

### Retrieving a run

{{< tabs "get-run" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}
Use `flyte.remote.Run.get()` to retrieve information about a run:

```python
import flyte

flyte.init_from_config()

# Get a run by name
run = flyte.remote.Run.get("my_run_name")

# Access basic information
print(run.url)        # UI URL for the run
print(run.action.phase)  # Phase of the main action
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}
Get a specific run:

```bash
flyte get run my_run_name
```

List all runs:

```bash
flyte get run
```

Use `--project` and `--domain` to scope results to a specific [project-domain pair](../../get-started/core-concepts/projects-and-domains).
For all available options, see the [CLI reference](../../../api-reference/flyte-cli#flyte-get-run).
{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

### Filtering runs by label

If runs were launched with [labels](./run-context#identity-and-resources) — arbitrary `key=value` metadata attached at launch — you can filter the run list by those labels. Multiple label filters combine with **AND** semantics: a run must match every label you specify to be returned.

{{< tabs "filter-by-label" >}}
{{< tab "CLI" >}}
{{< markdown >}}
Filter by one or more `key=value` labels:

```bash
flyte get run --with-label team=ml --with-label env=prod
```

Filter by the presence of a label key, regardless of its value:

```bash
flyte get run --with-label-key team
```
{{< /markdown >}}
{{< /tab >}}
{{< tab "Programmatic" >}}
{{< markdown >}}
`flyte.remote.Run.listall()` accepts the same filters and returns an iterator of runs:

```python
import flyte

flyte.init_from_config()

# Runs that carry BOTH labels (AND semantics)
for run in flyte.remote.Run.listall(with_labels={"team": "ml", "env": "prod"}):
    print(run.name)

# Runs that have the "team" label key set to any value
for run in flyte.remote.Run.listall(with_label_keys=["team"]):
    print(run.name)
```

In async code, use `flyte.remote.Run.listall.aio(...)` with `async for` instead.
{{< /markdown >}}
{{< /tab >}}
{{< tab "UI" >}}
{{< markdown >}}
In the run list, each run shows its labels as chips in the **Labels** column. Click a label chip to filter the list down to the runs that share that label.
{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

To attach labels to a run when you launch it, see [Run context](./run-context#identity-and-resources).

### Watching run progress

Monitor a run as it progresses through phases:

```python
# Wait for run to complete
run = flyte.run(my_task, input_data="test")
run.wait()  # Blocks until terminal state

# Check if done
if run.action.done():
    print("Run completed!")
```

### Getting detailed run information

Use `flyte.remote.RunDetails` for the run's spec and the details of its root action:

```python
run_details = flyte.remote.RunDetails.get(name="my_run_name")

# Access detailed information
print(run_details.pb2)  # Full protobuf representation
```

## Working with actions

Actions represent individual task executions within a run. Each action has a unique identifier within its parent run.

### Retrieving an action

{{< tabs "get-action" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
# Get a specific action by run name and action name
action = flyte.remote.Action.get(
    run_name="my_run_name",
    name="a0"  # Main action
)

# Access action information
print(action.phase)       # Current phase
print(action.task_name)   # Task being executed
print(action.start_time)  # Execution start time
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}
Get a specific action:

```bash
flyte get action my_run_name a0
```

List all actions for a run:

```bash
flyte get action my_run_name
```

For all available options, see the [CLI reference](../../../api-reference/flyte-cli#flyte-get-action).
{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

### Nested actions

A nested action, however deeply nested, is identified by the run name and its action name, which is unique within the run.
Nested action names are generated hashes rather than paths, so list them with `flyte get action my_run_name` to find the one you want:

```python
# Get a nested action
nested_action = flyte.remote.Action.get(
    run_name="my_run_name",
    name="<action-name>"  # Nested action name, from `flyte get action`
)
```

### Getting detailed action information

Use `flyte.remote.ActionDetails` for comprehensive action information:

```python
action_details = flyte.remote.ActionDetails.get(
    run_name="my_run_name",
    name="a0"
)

# Access detailed information
print(action_details.pb2)  # Full protobuf representation
```

## Accessing logs

Each action captures the logs emitted by its task, per attempt. Stream them from the CLI with `flyte get logs`, or view them on the action in the console. For details and all available options, see [View logs](./view-logs).

```bash
# Logs for the run's main action
flyte get logs my_run_name

# Logs for a specific action
flyte get logs my_run_name <action-name>
```

{{< variant union >}}
{{< markdown >}}
The console also charts each attempt's CPU, memory, and GPU use on the **Metrics** tab. See [View metrics](./view-metrics).
{{< /markdown >}}
{{< /variant >}}

## Retrieving inputs and outputs

{{< tabs "get-io" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}
`Run` and `ActionDetails` objects provide methods to retrieve inputs and outputs. An `Action` doesn't. Call `action.details()` to get its `ActionDetails` first:

```python
run = flyte.remote.Run.get("my_run_name")

# Get inputs - returns ActionInputs (dict-like)
inputs = run.inputs()
print(inputs)  # {"param_name": value, ...}

# Get outputs - returns tuple
outputs = run.outputs()
print(outputs)  # (result1, result2, ...)

# Single output
single_output = outputs[0]

# No outputs are represented as (None,)
```

**Important notes:**

- **Inputs**: Returned as `flyte.remote.ActionInputs`, a dictionary with parameter names as keys and values as the actual data passed in
- **Outputs**: Always returned as `flyte.remote.ActionOutputs` tuple, even for single outputs or no outputs
- **No outputs**: Represented as `(None,)`
- **Availability**: Outputs are only available if the action completed successfully
- **Type safety**: Flyte's rich type system converts data to an intermediate representation, allowing retrieval even without the original dependencies installed
{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}
Get inputs and outputs for a run:

```bash
flyte get io my_run_name
```

Get inputs and outputs for a specific action:

```bash
flyte get io my_run_name <action-name>
```

For all available options, see the [CLI reference](../../../api-reference/flyte-cli#flyte-get-io).
{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

### Handling failures

To raise a finished run's failure as a typed exception, wait on the run and call
`flyte.remote.Run.raise_for_status()`. It raises the same exception a parent task gets when a sub-action fails.
Requires `flyte` 2.10.3 or later. For details, see
[Handling the failure of a run you launched](../task-programming/error-handling#handling-the-failure-of-a-run-you-launched).

If an action fails, outputs are not available, but you can retrieve error information:

```python
action = flyte.remote.Action.get(run_name="my_run_name", name="a0")

if action.phase == flyte.models.ActionPhase.FAILED:
    # Get error details instead of outputs
    action_details = flyte.remote.ActionDetails.get(
        run_name="my_run_name",
        name="a0"
    )
    print(action_details.error_info)
```

## Understanding data storage

Flyte handles different types of data differently, as explained in [data flow](../../run-scaling/data-flow):

- **Parameterized data** (primitives, small objects): Returned directly in inputs/outputs
- **Large data** (files, directories, DataFrames, models): Stored in cloud storage (S3, GCS, Azure Blob Storage)

When you retrieve outputs containing large data, Flyte returns references rather than the actual data. To access the actual raw data, you need proper cloud storage permissions and configuration.

## Accessing large data from cloud storage

To download and work with files, directories, and DataFrames stored in cloud object storage, you must configure storage access with appropriate credentials.

### S3 storage access

To access data stored in Amazon S3:

**1. Set environment variables:**

```bash
export FLYTE_AWS_ACCESS_KEY_ID="your-access-key-id"
export FLYTE_AWS_SECRET_ACCESS_KEY="your-secret-access-key"
```

`flyte.storage.S3.auto()` reads these Flyte-specific variables. They aren't the standard `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. Set them to your IAM user's access keys. If you don't already have them, follow the AWS guide on [managing access keys for IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html) to create them.

For temporary credentials, also set `FLYTE_AWS_SESSION_TOKEN`, or pass `session_token` to `flyte.storage.S3`. Flyte sends the session token only together with an access key ID and secret access key. Requires `flyte` 2.17.3 or later.

**2. Initialize Flyte with S3 storage configuration:**

```python
import flyte
import flyte.storage

# Auto-configure from environment variables
flyte.init_from_config(
    storage=flyte.storage.S3.auto(region="us-east-2")
)

# Or provide credentials explicitly
flyte.init_from_config(
    storage=flyte.storage.S3(
        access_key_id="your-access-key-id",
        secret_access_key="your-secret-access-key",
        region="us-east-2"
    )
)
```

**3. Access data from outputs:**

```python
run = flyte.remote.Run.get("my_run_name")
outputs = run.outputs()

# Outputs containing files, dataframes, etc. can now be downloaded
dataframe = outputs[0]
df = await dataframe.open(pd.DataFrame).all()
```

### GCS storage access

To access data stored in Google Cloud Storage:

**1. Set environment variables:**

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account-key.json"
```

This is the standard Google Cloud authentication method using service account credentials.

**2. Initialize Flyte with GCS storage configuration:**

```python
import flyte
import flyte.storage

# Auto-configure from environment
flyte.init_from_config(
    storage=flyte.storage.GCS.auto()
)

# Or configure explicitly
flyte.init_from_config(
    storage=flyte.storage.GCS()
)
```

**3. Access data from outputs:**

```python
run = flyte.remote.Run.get("my_run_name")
outputs = run.outputs()

# Download data as needed
file_output = outputs[0]
# Work with file output
```

### Azure Blob Storage access

To access data stored in Azure Blob Storage (ABFS):

**1. Set environment variables:**

For storage account key authentication:

```bash
export AZURE_STORAGE_ACCOUNT_NAME="your-storage-account"
export AZURE_STORAGE_ACCOUNT_KEY="your-account-key"
```

For service principal authentication:

```bash
export AZURE_TENANT_ID="your-tenant-id"
export AZURE_CLIENT_ID="your-client-id"
export AZURE_CLIENT_SECRET="your-client-secret"
export AZURE_STORAGE_ACCOUNT_NAME="your-storage-account"
```

`flyte.storage.ABFS.auto()` also reads Flyte-prefixed versions of these variables: `FLYTE_AZURE_STORAGE_ACCOUNT_NAME`, `FLYTE_AZURE_STORAGE_ACCOUNT_KEY`, `FLYTE_AZURE_TENANT_ID`, `FLYTE_AZURE_CLIENT_ID`, and `FLYTE_AZURE_CLIENT_SECRET`. If any of them is set, it reads only the prefixed names and ignores the generic `AZURE_*` ones. Use the prefixed names when the generic names are already set for other Azure tools, such as adlfs, deltalake, or the Azure SDKs, and point to a different storage account. Requires `flyte` 2.12.3 or later.

**2. Initialize Flyte with Azure storage configuration:**

```python
import flyte
import flyte.storage

# Auto-configure from environment variables
flyte.init_from_config(
    storage=flyte.storage.ABFS.auto()
)

# Or provide credentials explicitly
flyte.init_from_config(
    storage=flyte.storage.ABFS(
        account_name="your-storage-account",
        account_key="your-account-key"
    )
)

# Or use service principal
flyte.init_from_config(
    storage=flyte.storage.ABFS(
        account_name="your-storage-account",
        tenant_id="your-tenant-id",
        client_id="your-client-id",
        client_secret="your-client-secret"
    )
)
```

**3. Access data from outputs:**

```python
run = flyte.remote.Run.get("my_run_name")
outputs = run.outputs()

# Download data as needed
directory_output = outputs[0]
# Work with directory output
```

### Storage settings for other libraries

Libraries that make their own object store requests, such as delta-rs, Lance, Polars, and SlateDB, don't read Flyte's storage configuration on their own. The [Lance plugin](../../../integrations/lance/_index) passes it for you. To point another library at the same store, call `await flyte.storage.get_storage_options(path)` after initializing Flyte. It returns a `flyte.storage.StorageOptions` with two fields:

- `options`: a dictionary of string settings under the names the Rust `object_store` crate uses, such as `endpoint`, `access_key_id`, `secret_access_key`, `session_token`, `region`, and `allow_http`. Pass it as the library's storage options. It can hold secrets, so it's left out of the object's repr. It's empty for a local path.
- `expires_at`: when the credentials in `options` expire, or `None` if they don't. If it's set, call `get_storage_options()` again before that time.

Flyte's retry and timeout settings aren't included. Requires `flyte` 2.17.3 or later.

## Complete example

Here's a complete example showing how to launch a run and interact with it:

```python
import flyte
import flyte.storage

# Initialize with storage access
flyte.init_from_config(
    storage=flyte.storage.S3.auto(region="us-east-2")
)

# Define and run a task
env = flyte.TaskEnvironment(name="data_processing")

@env.task
async def process_data(input_value: str) -> str:
    return f"Processed: {input_value}"

# Launch the run
run = flyte.run(process_data, input_value="test_data")

# Monitor progress
print(f"Run URL: {run.url}")
run.wait()

# Check status
if run.action.done():
    print(f"Run completed with phase: {run.action.phase}")

    # Get inputs and outputs
    inputs = run.inputs()
    print(f"Inputs: {inputs}")

    outputs = run.outputs()
    print(f"Outputs: {outputs}")

    # Access the result
    result = outputs[0]
    print(f"Result: {result}")
```

## API reference

### Key classes

- `flyte.remote.Run` - Represents a run with basic information
- `flyte.remote.RunDetails` - Detailed run information: the run spec and the root action's details
- `flyte.remote.Action` - Represents an action with basic information
- `flyte.remote.ActionDetails` - Detailed action information including error details
- `flyte.remote.ActionInputs` - Dictionary-like object containing action inputs
- `flyte.remote.ActionOutputs` - Tuple containing action outputs

### CLI commands

For complete CLI documentation and all available options, see the [Flyte CLI reference](../../../api-reference/flyte-cli):

- [`flyte get run`](../../../api-reference/flyte-cli#flyte-get-run) - Get run information
- [`flyte get action`](../../../api-reference/flyte-cli#flyte-get-action) - Get action information
- [`flyte get io`](../../../api-reference/flyte-cli#flyte-get-io) - Get inputs and outputs
- [`flyte get logs`](../../../api-reference/flyte-cli#flyte-get-logs) - Get action logs

### Storage configuration

- `flyte.storage.S3` - Amazon S3 configuration
- `flyte.storage.GCS` - Google Cloud Storage configuration
- `flyte.storage.ABFS` - Azure Blob Storage configuration
- `flyte.storage.get_storage_options()` - Flyte's storage settings for libraries with their own object store client

For more details on data flow and storage, see [data flow](../../run-scaling/data-flow).

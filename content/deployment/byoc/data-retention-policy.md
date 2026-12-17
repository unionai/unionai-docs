---
title: Data retention policy
description: Which run data in the data plane object store can be deleted automatically, and when.
icon: calendar-x
weight: 4
variants: -flyte +union
---

# Data retention policy

Data retention policies determine how long workflow data is kept in the data plane object store. Unless Union.ai has set a retention period for your data plane, the data is kept until you delete it.

For the conceptual map of what's in the data plane bucket versus the control plane database, see [Where your data lives](../../user-guide/get-started/core-concepts/where-data-lives). This page describes which data is covered by the retention policy and what happens when data is deleted.

Union.ai sets retention periods for each data plane, and can set a different period for the bucket that holds raw data (offloaded values) than for the rest of the run's data. Retention periods are not adjustable through the UI or CLI. Contact Union.ai support to find out the retention period for your data plane.

## Data categories

A retention period applies to the following data:

- **Workflow execution data**: the per-run artifacts written during task execution:
   - Task inputs and outputs (the `inputs.pb` / `outputs.pb` protobuf payloads written by the platform during run setup and task execution).
   - Offloaded large values: `flyte.io.File`, `flyte.io.Dir`, `flyte.io.DataFrame`, and other reference-type payloads, in their default location. A custom location in another bucket, set with `raw_data_path` (see [Separating raw data from metadata](#separating-raw-data-from-metadata)), follows that bucket's lifecycle rules instead.
   - `Deck` and report artifacts.
   - Trace checkpoints.

When the age of the data reaches its bucket's retention period, it is deleted.

**Workflow code**, the code that `flyte deploy` or `flyte run --copy-style all` uploads, is not deleted by a retention period.

## Attempting to access deleted data

If you attempt to access deleted data, you will receive an error:

- When task input/output data is deleted, the Input/Output tabs in the UI display a *Not Found* error.
- When `Deck` data is deleted, the `Deck` view in the UI displays a *Not Found* error.
- When artifact references resolve to deleted blobs, the UI shows a URL that points to a no longer existing object.

To remedy these types of errors, you have to re-run the workflow that generated the data in question.

## Separating raw data from metadata

You can route a run's **raw data** (offloaded values such as `flyte.io.File`, `flyte.io.Dir`, `flyte.io.DataFrame`, and checkpoints) to a different bucket or prefix than the rest of the run's data, for example, to a bucket with its own lifecycle rules. Only the raw offloaded contents move; the `inputs.pb` / `outputs.pb` payloads still land in the configured metadata bucket. For the conceptual map of what "raw data" versus "metadata" means, see [Where your data lives](../../user-guide/get-started/core-concepts/where-data-lives).

You can set the raw-data path **per run**, or as a **default for a whole project or domain**.

### Per run

Set `raw_data_path` on an individual run from the client:

```python
import flyte

flyte.init_from_config()

run = flyte.with_runcontext(
    raw_data_path="s3://my-other-bucket/some/prefix",
).run(my_task, x=1)
```

Or use the `--raw-data-path` flag on `flyte run`:

```shell
flyte run --raw-data-path s3://my-other-bucket/some/prefix my_workflow.py main
```

### As a project or domain default

To point **all** runs in a project and/or domain at a separate raw-data path by default, set the `storage.raw_data_path` setting. This is self-service (no redeployment required) and settings resolve from broadest to narrowest scope (org → domain → project), so you can set a wide default and override it more specifically.

Edit the settings for a project and domain interactively, then set `storage.raw_data_path` to your bucket or prefix:

```shell
flyte edit settings --domain production --project ml-pipeline
```

You can also configure this in the Union UI under the project's settings. See [Settings](../../user-guide/get-started/core-concepts/settings#available-settings) for the full list of available settings (including `storage.raw_data_path`) and how scopes are resolved.

## Data retention and task caching

On a data plane with a retention period, Union.ai sets the default maximum age of cache entries below the retention period, so the cache doesn't point to outputs that have been deleted. A task that sets `max_age` on `flyte.Cache` overrides that default: with `max_age=0`, or a `max_age` longer than the retention period, a cache entry can outlive the outputs it points to. See [Caching](../../user-guide/tasks/task-configuration/caching).

---
title: flyteplugins.union.remote
description: "Union remote control plane objects."
icon: box-seam
version: 0.27.0
variants: -flyte +union
layout: py_api
---

# flyteplugins.union.remote

Union remote control plane objects.

This module provides remote object classes for Union-specific control plane
entities, following the same pattern as flyte.remote objects.

Example:
    from flyteplugins.union.remote import ApiKey

    # List all API keys
    keys = ApiKey.listall()
    for key in keys:
        print(key.client_id)

    # Create a new API key
    api_key = ApiKey.create(name="my-ci-key")
    print(api_key.client_secret)

    # Get a specific API key
    key = ApiKey.get(client_id="my-client-id")

    # Delete an API key
    ApiKey.delete(client_id="my-client-id")

    # Pod metrics of a run's task (root action, latest attempt) or of an app
    from flyteplugins.union.remote import Metrics

    for result in Metrics.get_for_action(run_name="my-run"):
        for series in result.series:
            print(result.name, series.labels, series.latest)

    Metrics.get_for_app(name="my-app", metrics=["app_requests"])
## Directory

### Classes

| Class | Description |
|-|-|
| [`ApiKey`](../flyteplugins.union.remote/apikey) | Represents a Union API Key (OAuth Application). |
| [`Assignment`](../flyteplugins.union.remote/assignment) | Represents role/policy assignments for an identity. |
| [`Cluster`](../flyteplugins.union.remote/cluster) | Represents a Union cluster. |
| [`ClusterConfig`](../flyteplugins.union.remote/clusterconfig) | The tracked ConfigMaps of a single cluster. |
| [`ClusterPool`](../flyteplugins.union.remote/clusterpool) | Represents a Union cluster pool — the configuration shared by its member clusters. |
| [`Environment`](../flyteplugins.union.remote/environment) | One environment version with its full spec, scaling and per-cluster status snapshots. |
| [`EnvironmentVersion`](../flyteplugins.union.remote/environmentversion) | One environment version as returned by the list call: its summary and per-cluster summaries. |
| [`Member`](../flyteplugins.union.remote/member) | Represents a Union organization member (user or application). |
| [`MetricResult`](../flyteplugins.union.remote/metricresult) | The result of querying one metric. |
| [`MetricSeries`](../flyteplugins.union.remote/metricseries) | One time series of a metric result, e.g. one container or one GPU device. |
| [`Metrics`](../flyteplugins.union.remote/metrics) | Pod metrics of a task's action attempt or of an app, as shown in the Union UI. |
| [`NodeGroup`](../flyteplugins.union.remote/nodegroup) | One declared node group of a cluster: a pool of nodes and the shape each node has. |
| [`NodeGroups`](../flyteplugins.union.remote/nodegroups) | A cluster's declared node groups, as stored, with the generation they were read at. |
| [`Org`](../flyteplugins.union.remote/org) | A Union organization, with the limits and entitlements it runs with. |
| [`OrgLimitRow`](../flyteplugins.union.remote/orglimitrow) | One limit or entitlement of an org: what it runs with, the tier default, and why they differ. |
| [`Policy`](../flyteplugins.union.remote/policy) | Represents a Union RBAC Policy. |
| [`Queue`](../flyteplugins.union.remote/queue) | Represents a Union scheduling queue. |
| [`Role`](../flyteplugins.union.remote/role) | Represents a Union RBAC Role. |
| [`SSHDebug`](../flyteplugins.union.remote/sshdebug) | Resolved SSH-into-task connect info for a running debug action. |
| [`Sandbox`](../flyteplugins.union.remote/sandbox) | Remote record for a standalone sandbox on Union. |
| [`SandboxBaseDisk`](../flyteplugins.union.remote/sandboxbasedisk) | Base disk recorded when a sandbox was created. |
| [`SandboxPool`](../flyteplugins.union.remote/sandboxpool) | The nodes of one runtime that run the organization's sandboxes in one cluster pool. |
| [`SandboxRun`](../flyteplugins.union.remote/sandboxrun) | One run of a sandbox: its first, or one a resume started. |
| [`SystemLogs`](../flyteplugins.union.remote/systemlogs) | Logs of the Union system components running on a cluster's dataplane. |
| [`User`](../flyteplugins.union.remote/user) | Represents a Union user. |
| [`VolumeExplore`](../flyteplugins.union.remote/volumeexplore) | A resolved `Volume` plus the IO to inspect and walk its lineage. |

### Errors

| Exception | Description |
|-|-|
| [`SandboxPoolExistsError`](../flyteplugins.union.remote/sandboxpoolexistserror) | ``SandboxPool.create``: the cluster pool already has a sandbox pool of that runtime. |
| [`SandboxPoolNotFoundError`](../flyteplugins.union.remote/sandboxpoolnotfounderror) | ``SandboxPool.get``, ``update`` or ``delete``: the cluster pool has no sandbox pool of that runtime. |
| [`SandboxTemplateMissingError`](../flyteplugins.union.remote/sandboxtemplatemissingerror) | The template run returned a cached template whose artifact no longer exists: make it with ``force``. |
| [`VolumeResolveError`](../flyteplugins.union.remote/volumeresolveerror) | No (or ambiguous) Volume-typed value could be resolved on an action. |

### Methods

| Method | Description |
|-|-|
| [`create_sandbox_template()`](#create_sandbox_template) | Make the template a sandbox pool in ``cluster_pool`` copies session disks from, and publish it. |


## Methods

#### create_sandbox_template()


> [!NOTE] This method can be called both synchronously or asynchronously.
> Default invocation is sync and will block.
> To call it asynchronously, use the function `.aio()` on the method name itself, e.g.,:
> `result = await create_sandbox_template.aio()`.
```python
def create_sandbox_template(
    cluster_pool: str,
    project: str | None = None,
    domain: str | None = None,
    image: str | flyte.Image | None = None,
    queue: str | None = None,
    force: bool = False,
) -> str
```
Make the template a sandbox pool in ``cluster_pool`` copies session disks from, and publish it.

Runs a task in ``project`` and ``domain`` (default: Flyte's) that makes an empty disk in the run's
storage and publishes it as the artifact ``sandbox-template-<cluster_pool>``. The task is cached, so
asking again returns the template already made. Pass the returned reference, or the artifact's name,
as a sandbox pool's ``template``. ``image`` replaces the task's container image (it needs FUSE,
``mkfs.ext4`` and this plugin). The task runs in the cluster pool, on ``queue`` if given (one of the
pool's), else on an active queue of the pool the project and domain can use.

``force`` makes a new template instead of returning the cached one. A cached template whose artifact
was deleted raises `SandboxTemplateMissingError`; one whose data was removed from storage (by a
bucket lifecycle rule, say) is not noticed. ``force=True`` rebuilds it in either case.



| Parameter | Type | Description |
|-|-|-|
| `cluster_pool` | `str` | |
| `project` | `str \| None` | |
| `domain` | `str \| None` | |
| `image` | `str \| flyte.Image \| None` | |
| `queue` | `str \| None` | |
| `force` | `bool` | |

**Returns:** The template's artifact, ``name:version``.


---
title: Versions, artifacts and lineage
icon: diagram-3
weight: 3
variants: -flyte +union
description: Publish each sealed Volume version to the artifact registry with a stable name and parent edges, pin a specific version from an unrelated run by locator, and copy versions into another bucket.
---

# Versions, artifacts and lineage

A volume's version history is durable on its own. This page is about reaching
it from outside: publishing versions to the artifact registry so they have
stable names and visible parent edges, addressing one exact version from
somewhere that has no task input to receive it, and copying versions into
another bucket.

## Tracking versions as artifacts

Every commit gives you an immutable version, but that history lives
inside the volume. Declaring the volume as an **artifact** also publishes each
sealed version to the artifact registry, where it has a stable name, is
searchable across runs, and carries an explicit parent edge to the version it
came from.

Declare the identity once, when the volume is created, and set
`produces_artifacts=True` on every task that returns the volume:

```python
@env.task(produces_artifacts=True)
async def build_index() -> RWVolume:
    vol = Volume.new(name="search-index", artifact=True)
    data = await vol.mount()

    build_into(data)

    return vol    # the committed version is published as artifact "search-index"
```

Both are needed. A task without `produces_artifacts=True` registers nothing and
raises no error, so the volume is missing from `flyte get volumes` and the
console. See [Task outputs as artifacts](../../../artifacts/task-outputs).

`artifact=True` publishes under the volume's own name. Pass a string to publish
under a different name, or a `flyte.artifacts.Metadata` when you want a
description and your own attributes:

```python
from flyte.artifacts import Metadata

vol = Volume.new(
    name="search-index",
    artifact=Metadata(
        name="product-search-index",
        description="FAISS index over the product catalog",
        attrs={"team": "search"},
    ),
)
```

Artifact identity belongs to the *lineage*, not to any one version, so you set
it when the volume is created or when you
[branch it](#branching-under-a-different-artifact) - never per commit. That is
why `commit()` and `finalize()` take no artifact name: renaming mid-stream would
split one version graph into two.

> [!NOTE]
> `Metadata(version=...)` and `Metadata(card=...)` are rejected on a volume.
> Versions are per-seal, and the card is rendered from each seal.

### Publishing a version

Returning the volume from a task publishes that seal as part of writing the
task's outputs: no extra call in your code, and no registry round trip inside
the task. This follows the same rule as any
[task output artifact](../../../artifacts/task-outputs): the task must be
declared with `produces_artifacts=True`, or the platform registers nothing.
Nothing warns you. A volume carries its own artifact identity, so it needs no
`flyte.artifacts.new()` wrapper.

The volume must be a top-level output: the return value itself, or one element
of a tuple return. A volume nested inside a list, a dictionary or a model is not
published, and no error is raised.

To publish a checkpoint partway through a task, ask for it on the commit:

```python
for epoch in range(100):
    train_one_epoch(data)
    if epoch % 10 == 0:
        await rw.commit(message=f"epoch {epoch}", publish_artifact=True)

return await rw.finalize(message="training complete")   # published too, if the volume declares an artifact
```

`publish_artifact=True` publishes from inside the task, so it doesn't depend on
`produces_artifacts`. It works even on a volume that declared no identity; the
artifact name then defaults to the volume's name.

Commits you don't publish are still durable versions - they are simply not in
the registry, much as a local commit is real but has not been pushed. The registry holds
the versions you chose to publish.

### Versions and parents

A published version defaults to the seal's **identity hash**, which covers the
committed index and where its chunks live. Every seal writes a new index, so
every seal is its own version; publishing the *same* seal twice is idempotent
rather than duplicating it. To choose the version string yourself, pass
`artifact_version="v3"` with `publish_artifact=True` to `commit()` or
`finalize()`. A version published by returning the volume uses the identity
hash, unless the caller declares the output with
[`flyte.artifacts.produces`](../../../artifacts/declared-artifacts): the
caller's declaration sets the name and version.

Each version records a parent edge pointing at the previous *published* version
of the same artifact, so the registry mirrors the branching shape of the
volume's own lineage. The **Lineage** tab in the UI shows the action that
produced a version, not this parent edge. Alongside any attributes you set,
every published version carries:

| Attribute | What it holds |
|---|---|
| `volume/name` | The volume's name |
| `volume/locator` | The locator of this version, for `Volume.from_locator()`, except as noted below |
| `volume/used_bytes` | Bytes used at the seal |
| `volume/inode_count` | Files, directories and symlinks at the seal |
| `volume/metadata_store` | The metadata store backing the volume |

When a task returns a mounted `RWVolume` and it's finalized as the task's
output, these attributes are read before that final seal. `volume/locator`,
`volume/used_bytes` and `volume/inode_count` then describe the volume's previous
commit, or are missing if it was never committed.

### Branching under a different artifact

`fork()` inherits its parent's artifact identity, so a branch keeps publishing
under the same name and the registry shows it as a continuation.

Give a branch its own artifact when it is genuinely a different thing. The first
version published under the new name still records the old one as its parent, so
the lineage stays connected across the rename:

```python
candidate = await base.fork(
    name="index-candidate",
    artifact="product-search-index-candidate",
)
```

Pass `artifact=None` to give a branch no artifact identity: returning it
publishes nothing, unless the caller declares the output with
`flyte.artifacts.produces`. `publish_artifact=True` on `commit()` or
`finalize()` still publishes a version, under the volume's name.

> [!NOTE]
> Publishing is best-effort by design. If the registry is unreachable the seal
> still succeeds, your data is still durable and still addressable by locator,
> and a warning records that the registry entry is missing. Local executions
> skip publishing altogether.

## Reference a volume across runs

The usual way to receive a volume is as a typed task input or from
`run.outputs`. When you instead want to pin a **specific version** and reach it
from an unrelated run (a config value, a scheduled job, an external system),
save its **locator**. Every committed version exposes one via the `locator`
property: a stable object-store address you can store anywhere.

```python
@env.task
async def publish() -> str:
    vol = Volume.new(name="my-dataset")
    await vol.mount()
    # ... write data ...
    ro = await vol.finalize(message="v1")
    return ro.locator                       # e.g. persist this string somewhere
```

Later, in a different run, with no shared task input, load it back with
`Volume.from_locator`. It returns a read-only `ROVolume` with everything
recovered (the data index, bucket, store type, stats and lineage), so you can
mount it directly or `fork()` it to branch and write:

```python
@env.task
async def consume(addr: str) -> int:
    ro = await Volume.from_locator(addr)    # -> ROVolume, no task context needed
    data = await ro.mount()                 # read-only
    return len(list(data.glob("**/*")))
```

The locator stays resolvable as long as the producing run's outputs are
retained. `locator` is `None` for a freshly created volume that hasn't been
committed yet: there's no published version to point at.

## Copy a volume to another bucket

`flyteplugins.union.io.Volume.clone()` copies a committed version into another
bucket, for example to promote an index you built in a development bucket into
staging. The copy is a volume of its own: its data lives only in the
destination, so the source can expire, be deleted, or lose access without
affecting it. Requires `flyteplugins-union` 0.19.1 or later.

```python
import flyte
from flyteplugins.union.io import ROVolume, allow_volumes

env = flyte.TaskEnvironment(
    name="promote-index",
    # boto3 copies between two S3 buckets
    image=flyte.Image.from_debian_base().with_pip_packages("flyteplugins-union", "boto3"),
    pod_template=allow_volumes(),
)

@env.task
async def promote(dev: ROVolume) -> ROVolume:
    return await dev.clone(
        "s3://staging-bucket/volumes",
        artifact="search-index-staging",
        publish_artifact=True,
    )
```

`clone()` copies the version's index and the data it references, nothing else.
The object store copies the data server-side (S3 `CopyObject`, a GCS rewrite,
an Azure blob copy), so none of it passes through the task. The clone has the
same type as the source: an `ROVolume` clones to an `ROVolume`, and a
[block volume](./block-volumes) to a block volume of the same size. Mount or
fork it like any other volume.

To write to a clone or its forks, make the clone with `flyteplugins-union`
0.26.3 or later. Writes to a clone made with an earlier version fail. Clone it
again with 0.26.3 or later to get a writable copy.

### Promote later versions

Keep iterating in the development bucket and promote each version you want:
version 10 today, version 15 next week. Clones of one volume, its versions, and
its forks share data in a destination, so promoting version 15 copies only the
data that version 10 didn't already bring. Both versions stay available in the
destination.

To find what the destination already holds, `clone()` compares the version
with an earlier clone there, the **baseline**. By default the baseline is the
last clone of the volume into that destination. Pass `since=` to choose it, for
example the latest version of the destination's artifact:

```python
from flyte.remote import Artifact

@env.task
async def promote_since(dev: ROVolume, staged: ROVolume) -> ROVolume:
    return await dev.clone(
        "s3://staging-bucket/volumes",
        artifact="search-index-staging",
        since=staged,
        publish_artifact=True,
    )

flyte.init_from_config()
run = flyte.run(
    promote_since,
    dev=Artifact.get("search-index"),
    staged=Artifact.get("search-index-staging"),
)
```

- `since=` must be a clone of the same volume into the same destination.
  Anything else raises `flyteplugins.union.errors.VolumeCloneUnsupported`.
- If the destination holds no earlier clone, or its index can't be read,
  `clone()` lists the destination's data instead. The result is the same, but
  the clone is slower.
- An older baseline can make `clone()` copy more than it needs to, never less.

### Clone options

| Parameter | What it sets |
|---|---|
| `destination` | The bucket URI to copy into, such as `s3://staging-bucket/volumes`. |
| `name` | The clone's name. Defaults to the source's name. |
| `artifact` | The clone's artifact identity, with the same values as on `fork()`. Defaults to the source's identity. |
| `publish_artifact`, `artifact_version` | Publish the clone to the artifact registry, as on `commit()`. |
| `since` | The baseline. Defaults to the last clone of the volume into `destination`. |
| `metadata_prefix` | Where the clone's index is written. Not inherited from the source. |
| `region` | The destination bucket's region (S3). Defaults to the source's region. |
| `concurrency` | Copy requests in flight. Defaults to `64`. |

### Copy behavior

- **Committed versions only.** `clone()` copies the last committed version. If
  the source is mounted, writes since its last `commit()` aren't included. A
  volume that has never been committed can't be cloned.
- **Destinations.** A destination in the source's bucket works on S3, GCS, and
  Azure. Copying between two S3 buckets needs `boto3` in the task image. Any
  other pair, including two GCS buckets, two Azure containers, or two different
  storage backends, raises `flyteplugins.union.errors.VolumeCloneUnsupported`.
- **Where the data lands.** As for every volume, the data is stored at the
  root of the destination bucket, not under the path in `destination`. That
  path holds the clone's bookkeeping.
- **Permissions.** The task's credentials need read and list access to the
  source bucket, and read, list, and write access to the destination bucket.
- **Where the index lives.** Inside a task, the clone's index is written with
  the task's outputs, like any version the task commits, and stays readable as
  long as that run's outputs are retained. Outside a task, it defaults to
  `<destination>/versions`. To write it elsewhere, pass `metadata_prefix=` an
  object-store prefix.
- **Artifacts.** Without `artifact=`, the clone keeps the source's artifact
  identity, so `publish_artifact=True` publishes it as a version of the
  source's artifact. Pass `artifact=` to publish under the destination's own
  name. See [Tracking versions as artifacts](#tracking-versions-as-artifacts).
- **Retries.** A failed clone publishes nothing and leaves only unreferenced
  data in the destination. Run it again.

## Next

- [Performance, caching and tuning](./performance) - commit cost is
  part of the write path; this is where the numbers are.
- [Use a volume in a task](./in-tasks) - where commits come from.

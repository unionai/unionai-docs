---
title: Container image artifacts
description: Browse the images the Union ImageBuilder built, by name and digest, and see each version's reference, platforms, size, creator, and requested recipe.
icon: boxes
weight: 10
variants: -flyte +union
---

# Container image artifacts

When the Union `ImageBuilder` builds an image, Union records it as an artifact of kind `container-image` in the project and domain of the build run. Only images built after your control plane started recording these artifacts have one. Images built earlier aren't added later. The `ImageBuilder` builds images when `image.builder` is set to `remote` (see [Remote `ImageBuilder`](../tasks/task-configuration/container-images#remote-imagebuilder)). Use these artifacts to find an image you built, copy its immutable reference, and trace it back to the run that built it.

Each image version is identified by its digest. A build that produces a digest already recorded for that image, including a cached build, does not add a version. No artifact is recorded when the image already exists in the registry, because no build runs. None is recorded either when the builder can't read the pushed image's digest back from the registry.

## Browse images in the UI

In the project sidebar, under **Infrastructure**, select **Images**, or select the **Images** tab on the project's **Artifacts** page. The list shows one row per image name:

| Column | Shows |
|--------|-------|
| **Name** | The image name. Expand the row to list its versions, each labeled by a short digest. |
| **Latest SHA** | The digest of the most recent version. |
| **Built** | When the build finished. Shows `—` when the build time wasn't recorded. Hover over it to see when the artifact was published. |
| **Size** | Compressed size, as a range when the image has several platforms. Shows `—` when the size wasn't recorded. |
| **Creator** | The user or application that started the build run. |

Select a version to open it in a drawer beside the list. The drawer shows:

- **Use image**: the image reference pinned to its digest, and a `flyte.Image.from_base()` snippet that uses it, each with a copy button.
- The version's digest (**SHA**), build time, platforms, per-platform compressed size, creator, and a link to the build run.
- **Contents and recipe**: the base image, the Python version, and the build layers in order. Apt and pip layers list the packages they requested. Other layers show only their type. This is the recipe the build was asked for, not an inventory of what was installed. Commands, environment variables, file paths, package and index URLs, and secret mounts are left out of the recipe.

Select **Open artifact** to go to the full artifact page, with its versions, metadata, and card.

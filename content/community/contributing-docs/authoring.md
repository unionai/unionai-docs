---
title: Authoring
description: Create pages, control their visibility and order, add notices and links, and generate content from Python or Jupyter.
icon: pencil
weight: 2
variants: +flyte +union
---

# Authoring

This page covers how to write and structure docs pages: creating files, controlling page visibility, linking, notices, and generating content from Python or Jupyter.
Before you start, [set up a local docs dev environment](./quick-start) so you can preview your changes.
For the editorial conventions to follow, see the [writing guidelines](./writing-guidelines); when you are ready to open a pull request, see [Submit a contribution](./submitting-contributions).

## Getting started

Content is located in the `content` folder.

To create a new page, create a new Markdown file in the appropriate folder and start writing.

## Live preview

While editing, use Hugo's live preview: run `make dev` and open `http://localhost:1313`.
The preview updates automatically as you edit.
See [Set up a local docs dev environment](./quick-start) for the full setup.

## Page visibility

This site uses variants, which means different "flavors" of the content.
For a given page, its variant visibility is governed by the `variants:` field in the front matter of the page source.
For each variant you specify `+<variant>` to include or `-<variant>` to exclude it.
For example:

```markdown
---
title: My Page
variants: -flyte +union
---
```

In this example the page will be:

* Included in the Union variant.
* Excluded from the Flyte variant.

> [!NOTE]
> All variants must be explicitly listed in the `variants` field.
> This helps avoid missing or extraneous pages.

## Page order

Pages are ordered by the value of `weight` field (an integer >= 0) in the frontmatter of the page,

1. The higher the weight the lower the page sits in navigation ordering among its peers in the same folder.
2. Pages with no weight field (or `weight = 0`) will be ordered last.
3. Pages of the same weight will be sorted alphabetically by their title.
4. Folders are ordered among their peers (other folders and pages at the same level of the hierarchy) by the weight of their `_index.md` page.

For example:

```markdown
---
title: My Page
weight: 3
---
```

## Page settings

| Setting            | Type | Description                                                                       |
| ------------------ | ---- | --------------------------------------------------------------------------------- |
| `top_menu`         | bool | If `true`, a top-level section becomes a collapsible root of the left sidebar tree. The root renders expanded when the current page is inside it, and collapsed otherwise until the reader opens it |
| `sidebar_expanded` | bool | If `true`, force this section to render expanded in the sidebar even when it is not on the active path. Has no effect on a `top_menu` root. Use sparingly. By default, sections collapse and only the active path expands automatically. |
| `site_root`        | bool | If `true` indicates that the page is the site landing page                        |
| `toc_max`          | int  | Maximum heading to incorporate in the right navigation table of contents.         |

## Conditional content

The site has "flavors" of the documentation. We use the `{{</* variant */>}}` tag to control
which content is rendered on which flavor.

Refer to [**Variants**](./shortcodes#variants) for detailed explanation.

## Linking to the API reference

API identifiers and methods that you mention in prose or in Python code blocks are linked to the API reference automatically. You don't need to write explicit Markdown links for them.

```markdown
✅  A `flyte.io.File` is a reference to an offloaded file.
✅  A `Trigger` defines when an environment's tasks should run.
✅  Call `flyte.init()` before submitting a run.

❌  A [`flyte.io.File`](../../api-reference/flyte-sdk/flyte.io/file) …
❌  Call [`flyte.init()`](../../api-reference/flyte-sdk/flyte/_index#init) …
```

What gets linked:

- **Class names** in inline code, in either fully-qualified or short form: `` `flyte.io.File` ``, `` `File` ``, `` `flyte.Trigger` ``, `` `Trigger` ``.
- **Method names** in inline code, only when fully qualified: `` `flyte.init()` ``, `` `flyte.report.log()` ``. Bare `` `init` ``, `` `log` ``, `` `run` `` are not linked: those names are too generic.
- **Python identifiers in fenced code blocks** when they resolve through one of the block's `import` statements.

Trailing `()` and a leading `@` are stripped before lookup, so `` `flyte.init()` ``, `` `flyte.init` ``, and `` `@flyte.trace` `` all match.

### Sigils for special cases

Three sigils let you override the default behavior. Each must be the entire content of the backticks.

| Sigil | Meaning | Example |
|---|---|---|
| `` `[[X]]` `` | Force-link by last-segment lookup; render as `X`. Useful for short forms not in the linkmap (e.g. method short names). | `` `[[get_tab]]` `` → links to `flyte.report.get_tab` |
| `` `[[X\|Y]]` `` | Link to `X`, render as `Y`. Useful to disambiguate the target while rendering a shorter or different label. | `` `[[flyte.remote.Trigger\|Trigger]]` `` |
| `` `{{X}}` `` | Opt-out: render `X` with no link, even if `X` is in the linkmap. Use when the backticked text refers to something other than the Flyte identifier (a variable name, a different library, etc.). | `` `{{File}}` `` |

When in doubt, write the bare backticked identifier and let the linker handle it. Reach for sigils only when the default does the wrong thing.

## Warnings and notices

You can write regular Markdown and use the notation below to create information and warning boxes:

```markdown
> [!NOTE] This is the note title
> You write the note content here. It can be
> anything you want.
```

Or if you want a warning:

```markdown
> [!WARNING] This is the title of the warning
> And here you write what you want to warn about.
```

## Special content generation

There are various short codes to generate content or special components (tabs, dropdowns, etc.)

Refer to [**Content Generation**](./shortcodes) for more information.

## Python generated content

You can generate pages from markdown-commented Python files.

At the top of your `.md` file, add:

```markdown
---
layout: py_example
example_file: /path/to/your/file.py
run_command: union run --remote tutorials//path/to/your/file.py main
source_location: https://www.github.com/unionai/unionai-examples/tree/main/tutorials/path/to/your/file.py
---
```

Where the referenced file looks like this:

```python
# # Credit Default Prediction with XGBoost & NVIDIA RAPIDS
#
# In this tutorial, we will use NVIDIA RAPIDS `cudf` DataFrame library for preprocessing
# data and XGBoost, an optimized gradient boosting library, for credit default prediction.
# We'll learn how to declare NVIDIA  `A100` for our training function and `ImageSpec`
# for specifying our python dependencies.
# {{run-on-union}}
# ## Declaring workflow dependencies
#
# First, we start by importing all the dependencies that is required by this workflow:
import os
import gc
from pathlib import Path
from typing import Tuple
import fsspec
from flytekit import task, workflow, current_context, Resources, ImageSpec, Deck
from flytekit.types.file import FlyteFile
from flytekit.extras.accelerators import A100
```

Note that the text content is embedded in comments as Markdown, and the code is normal python code.

The generator will convert the markdown into normal page text content and the code into code blocks within that Markdown content.

### Run on Union instructions

We can add the run on Union instructions anywhere in the content.
Annotate the location you want to include it with `{{run-on-union}}`. Like this:

```markdown
# The quick brown fox wants to see the Union instructions.
#
# {{run-on-union}}
#
# And it shall have it.
```

The resulting **Run in Union** section in the rendered docs will include the run command and source location,
specified as `run_command` and `source_location` in the front matter of the corresponding `.md` page.

## Jupyter notebooks

You can also generate pages from Jupyter notebooks.

At the top of your.md file, add:

    ---
    jupyter_notebook: /path/to/your/notebook.ipynb
    ---

Jupyter notebook conversion is handled automatically as part of the production build:

```bash
make dist
```

The conversion tool is located at `unionai-docs-infra/tools/jupyter_generator`.

**Committing the change:** When the PR is pushed, a CI check verifies consistency between the notebook and its generated content. Please ensure that if you change the notebook, you run `make dist` to update the generated page.

## Mapped keys (`{{</* key */>}}`)

Key is a very special command that allows us to define mapped values to a variant.
For example, the product name changes if it is Flyte, Union.ai, etc. For that,
we can define a single key `product_full_name` and map it to reflect automatically,
without the need to `if variant` around it.

Please refer to [{{</* key */>}} shortcode](./shortcodes#key) for more details.

## Mermaid graphs

To embed Mermaid diagrams in a page, insert the code inside a block like this:

    ```mermaid
    your mermaid graph goes here
    ```

Also add `mermaid: true` to the top of your page to enable rendering.

> [!NOTE]
> You can use [Mermaid's playground](https://www.mermaidchart.com/play) to design diagrams and get the code

---
title: Logging
description: The two loggers Flyte uses, and how to set each level independently.
icon: journal-text
weight: 15
variants: +flyte +union
---

# Logging

Flyte uses two separate loggers, each with its own level:

- The **framework logger** (`flyte`): Flyte's own internal messages. Lines are prefixed with `[flyte]`. Defaults to `WARNING`.
- The **user logger** (`flyte.user`): the logger you get from `flyte.logger`, for your own application messages. Defaults to `INFO`.

Splitting the two lets you turn up Flyte's internal logging for debugging without flooding your output with framework noise during normal use, and vice versa.

## Set the logging level with environment variables

The quickest way to set the level is via environment variables. When you launch a remote run, Flyte sends the effective framework and user log levels with it, so `LOG_LEVEL` and `USER_LOG_LEVEL` apply in the remote task too. `LOG_FORMAT` carries over only when you launch with the `flyte` CLI, which reads it as its `--log-format` option. A run launched with `flyte.with_runcontext()` uses that function's `log_format` argument, which defaults to `console`. `DISABLE_RICH_LOGGING`, `FLYTE_RESET_ROOT_LOGGER` and `FLYTE_WRAP_ROOT_HANDLERS`, set in your shell, affect only the local process.

| Variable | Controls | Default |
|----------|----------|---------|
| `LOG_LEVEL` | The framework logger (`flyte`) | `WARNING` |
| `USER_LOG_LEVEL` | The user logger (`flyte.user`) | `INFO` |
| `LOG_FORMAT` | Output format: `console` or `json` | `console` |
| `DISABLE_RICH_LOGGING` | If set (to any value), disables the Rich-formatted console handler | *unset* |
| `FLYTE_RESET_ROOT_LOGGER` | If set to `1`, resets the root logger so third-party library logs are captured as JSON too (see [JSON logging and third-party libraries](#json-logging-and-third-party-libraries)) | *unset* |
| `FLYTE_WRAP_ROOT_HANDLERS` | If set to `0` (or `false`, `no`, `off`), Flyte doesn't wrap the formatters of existing root handlers with the run/action context (`flyte` 2.16.0 or later) | *unset* (wrap) |

For example, to see Flyte's internal debug messages:

```bash
LOG_LEVEL=debug flyte run --local my_workflow.py main
```

`LOG_LEVEL` accepts either a **named level** (`critical`, `error`, `warning` or `warn`, `info`, `debug`, case-insensitive) or a **numeric** Python logging level, such as `10` (`DEBUG`) or `20` (`INFO`):

```bash
LOG_LEVEL=10 USER_LOG_LEVEL=debug flyte run --local my_workflow.py main
```

An unrecognized `LOG_LEVEL` falls back to `WARNING`.

With the `flyte` CLI, `USER_LOG_LEVEL` is read as the value of the `--user-log-level` option, so it accepts only `debug`, `info`, `warning`, `error` or `critical` (case-insensitive). Any other value, including `warn` or a number, makes the command exit with an `Invalid value for '--user-log-level'` error. Without the CLI, such as when you call `flyte.init()` from your own script, `USER_LOG_LEVEL` accepts the same values as `LOG_LEVEL`, and an unrecognized value falls back to `INFO`.

## Set the framework verbosity from the CLI

The `flyte` CLI's `-v` flag is a shorthand for the **framework** log level (the `flyte` logger). It's a global option, so it goes *before* the subcommand, and repeating it raises the verbosity:

| Flag | Framework level |
|------|-----------------|
| *(none)* | `LOG_LEVEL` env var, else `WARNING` |
| `-v` | `WARNING` |
| `-vv` | `INFO` |
| `-vvv` | `DEBUG` |

```bash
flyte -vvv run --local my_workflow.py main
```

`-v` controls only the framework logger; it does **not** change your task (user) log level. Set that separately with `--user-log-level` (also a global option, so likewise before the subcommand), or the `USER_LOG_LEVEL` environment variable:

```bash
flyte --user-log-level debug run --local my_workflow.py main
```

## Set the logging level with `flyte.init()`

You can also set logging when you initialize the SDK. The `log_level` and `user_log_level` parameters take numeric Python logging levels:

```python
import logging
import flyte

flyte.init(
    log_level=logging.DEBUG,        # framework logger
    user_log_level=logging.INFO,    # user logger
    log_format="console",           # or "json"
)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `log_level` | `int` | `LOG_LEVEL` env var, else `WARNING` | Level for the framework logger (`flyte`). |
| `user_log_level` | `int` | `USER_LOG_LEVEL` env var, else `INFO` | Level for the user logger (`flyte.user`). |
| `log_format` | `"console"` \| `"json"` | `LOG_FORMAT` env var, else `"console"` | Output format. |
| `reset_root_logger` | `bool` | `False` | When `True`, Flyte clears the root logger's existing handlers and installs its own, set to the framework `log_level`: third-party log lines below that level aren't shown. With `flyte` 2.12.5 or later, Python warnings are also routed through Flyte's root handler and filtered the same way, so with `log_level` above `WARNING` they aren't shown. When `False` (the default), Flyte leaves your existing root handlers in place and wraps their formatters so third-party log lines also carry the run/action context, unless `wrap_root_handlers` is `False`. |
| `wrap_root_handlers` | `bool` | `FLYTE_WRAP_ROOT_HANDLERS` env var, else `True` | When `False`, Flyte leaves existing root handlers' formatters unchanged instead of wrapping them with the run/action context. Ignored when `reset_root_logger` is `True`. Also accepted by `flyte.init_from_config()`. Requires `flyte` 2.16.0 or later. |

> [!NOTE]
> Explicit `flyte.init()` arguments take precedence over the environment variables, except `reset_root_logger`: if `FLYTE_RESET_ROOT_LOGGER` is `1`, the root logger is reset even when you pass `reset_root_logger=False`. An argument left unset falls back to the corresponding environment variable, then to the built-in default.

## Write to the user logger

Use `flyte.logger` for your own application messages so they render with the same run/action context as Flyte's output:

```python
import flyte

flyte.logger.info("Processing %d records", len(records))
flyte.logger.debug("Intermediate value: %r", value)
```

## JSON logging and third-party libraries

Setting `LOG_FORMAT=json` (or `log_format="json"`) switches Flyte's output to JSON — but only for the two Flyte loggers, `flyte` and `flyte.user`. Both have propagation disabled, so neither reaches the Python **root logger**. Third-party libraries (`urllib3`, `boto3`, your own dependencies) typically emit through the root logger, so their lines are not converted to JSON: your Flyte output is JSON, but library log lines stay plain text.

This matters when you ship logs to a cloud logging backend — Google Cloud Logging (Stackdriver), AWS CloudWatch, Datadog — that expects one consistent JSON format across every line.

To make third-party lines JSON as well, also set `reset_root_logger=True`. Flyte then clears the root logger's existing handlers and attaches a JSON handler at the root, so every library that propagates to the root logger is captured as JSON. With `flyte` 2.12.5 or later, Flyte also routes Python warnings (`warnings.warn()`) through that handler, as `WARNING` records from the `py.warnings` logger, instead of leaving them as plain text on stderr:

```python
import flyte

flyte.with_runcontext(
    log_format="json",
    reset_root_logger=True,
).run(main)
```

By default (`reset_root_logger=False`), Flyte does **not** clear the root logger; it only wraps your existing root handlers so their lines carry the run/action context. The root reset is what makes third-party output uniform JSON.

`flyte.with_runcontext()` applies the reset only in the remote task. To reset the root logger in your local process as well, pass `reset_root_logger=True` to `flyte.init()`, or use the `flyte` CLI's global `--reset-root-logger` flag.

If your application formats its own root handlers, for example as JSON, Flyte's default wrapping adds the run/action prefix to each of their lines. To keep their output unchanged, pass `wrap_root_handlers=False` (`flyte` 2.16.0 or later) to `flyte.init()` or `flyte.init_from_config()`, or set `FLYTE_WRAP_ROOT_HANDLERS=0`. Passing `wrap_root_handlers=False` to `flyte.with_runcontext()` sets `FLYTE_WRAP_ROOT_HANDLERS=0` in the task container, so it applies only in the remote task, the way `reset_root_logger=True` sets `FLYTE_RESET_ROOT_LOGGER=1`.

### Set it at registration with `FLYTE_RESET_ROOT_LOGGER`

Passing `reset_root_logger=True` to `flyte.with_runcontext()` automatically injects `FLYTE_RESET_ROOT_LOGGER=1` into the task container, so the reset happens in the remote task.

To configure it on the task environment instead — resetting the root logger for every run, at registration time rather than per-run — set the environment variable directly. The value must be the string `1`:

```python
import flyte

env = flyte.TaskEnvironment(
    name="my_env",
    env_vars={
        "FLYTE_RESET_ROOT_LOGGER": "1",
    },
)
```

Runs you launch with the `flyte` CLI or `flyte.with_runcontext()` set `LOG_FORMAT` themselves, defaulting to `console`, and that value overrides one in `env_vars`. For JSON output from those runs, launch with `log_format="json"` in `flyte.with_runcontext()` or with `flyte --log-format json run`. The root handler uses the same format.

## Related

The same logging parameters can be set per-run via `flyte.with_runcontext()`. See the [Logging parameters](../task-deployment/run-context#logging) in the run context reference.

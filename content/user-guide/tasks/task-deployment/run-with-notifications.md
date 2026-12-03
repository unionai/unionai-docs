---
title: Run with notifications
description: Fire a notification when a run reaches a terminal state.
icon: bell
weight: 13
variants: -flyte +union
---

# Run with notifications

You can attach notifications to a single run by passing them to `flyte.with_runcontext()`.
Notifications fire when the run reaches the terminal execution phase; no trigger or persistent deployment is required.

{{< code file="/unionai-examples/v2/user-guide/task-deployment/run-with-notifications/run_with_notifications.py" fragment="run-with-notifications" lang="python">}}

Pass a single notification or a tuple of notifications. The supported notification types are `Slack`, `Email`, `Teams`, and `Webhook`. `flyte.notify` also exports `NamedDelivery` and `NamedRule`, but you can't use them: Union.ai rejects a run that includes them, and a local run skips them.

> [!NOTE]
> Delivery details such as `webhook_url` and `recipients` are plain values, sent to the backend with the run when you submit it. The example reads `SLACK_WEBHOOK_URL` from your local environment at submission, not inside the task, and a notification can't reference a secret. To choose the destination at runtime, for example a different webhook on each cluster, [send the notification from your code](./notify-from-code).

> [!NOTE]
> To attach notifications to every run created by a scheduled trigger, set `notifications` on the `flyte.Trigger` object instead. See [Notifications](../../triggers/trigger-notifications).

## Execution phases

The `on_phase` parameter accepts a single phase or a tuple of phases from `flyte.models.ActionPhase`:

| Phase | Description |
|-------|-------------|
| `ActionPhase.SUCCEEDED` | Run completed successfully |
| `ActionPhase.FAILED` | Run failed with an error |
| `ActionPhase.TIMED_OUT` | Run exceeded its timeout |
| `ActionPhase.ABORTED` | Run was manually aborted |

## Template variables

The backend substitutes template variables at delivery time in these fields:

- `flyte.notify.Slack`: `message` and `blocks`
- `flyte.notify.Teams`: `title`, `message`, and `card`
- `flyte.notify.Email`: `subject`, `body`, and `html_body`
- `flyte.notify.Webhook`: `body`

Other fields aren't substituted. In particular, a variable in a webhook's `url` or `headers` value isn't replaced: the backend uses it as written.

The available variables:

| Variable | Description |
|----------|-------------|
| `{{.Run.Project}}` | Project name |
| `{{.Run.Domain}}` | Domain name |
| `{{.Run.Name}}` | Run ID |
| `{{.Phase}}` | Execution phase |
| `{{.Error}}` | Error message (failed) or abort reason (aborted) |

## Slack notifications

`notify.Slack` sends a message to a Slack channel via an [incoming webhook](https://api.slack.com/messaging/webhooks).

**Simple message:**

{{< code file="/unionai-examples/v2/user-guide/task-configuration/notifications/notifications.py" fragment="slack-notification" lang="python">}}

**Rich formatting with [Block Kit](https://api.slack.com/block-kit):**

Use `blocks` instead of `message` for structured layouts. When `blocks` is provided, `message` is ignored.

{{< code file="/unionai-examples/v2/user-guide/task-configuration/notifications/notifications.py" fragment="notification-blocks" lang="python">}}

## Email notifications

`notify.Email` sends an email notification. Provide `body` for the plain-text part and `html_body` for the HTML part. On a remote run, the email always has an HTML part: if you omit `html_body`, that part reads "No HTML body", and mail clients that display HTML show that text instead of `body`.

{{< code file="/unionai-examples/v2/user-guide/task-configuration/notifications/notifications.py" fragment="email-extended-notification" lang="python">}}

To receive emails locally while developing, start a debug SMTP server before running your script:

```bash
# Python >= 3.12
pip install aiosmtpd
python -m aiosmtpd -n -l localhost:25
```

The server prints received emails to stdout. A local run always sends email to `localhost` on port 25, and the port can't be changed, so the server must listen on port 25. On Linux, only root can listen on a port below 1024 by default: run the command with `sudo`, using the Python interpreter where you installed `aiosmtpd`.

---
title: Deploy and manage triggers
description: Deploy triggers with their task, activate or deactivate them, and delete them.
icon: toggles
weight: 8
variants: +flyte +union
---

# Deploy and manage triggers

Triggers are deployed with their task, and you can switch them off without deleting them. To pause a nightly job during a data migration, deactivate its trigger and reactivate it afterwards.

## Deploying a task with triggers

We recommend that you define your triggers in code together with your tasks and deploy them together.

The {{< key product_name >}} UI displays:

{{< variant union >}}
{{< markdown >}}
* `Owner` - who last deployed the trigger.

* `Last updated` - who last activated or deactivated the trigger and when. Redeploying an existing trigger without changing whether it's active leaves `Last updated` as it was. It can then name someone other than the `Owner`.

* `Last Run` - when was the last run created by this trigger.
{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}
* `Owner` - doesn't identify who deployed the trigger. The open-source Flyte backend doesn't record who deploys, activates or deactivates a trigger.

* `Last updated` - when the trigger was last activated or deactivated. Redeploying an existing trigger without changing whether it's active leaves `Last updated` as it was.

* `Last Run` - when was the last run created by this trigger.
{{< /markdown >}}
{{< /variant >}}

For development and debugging purposes, you can adjust and deploy individual triggers from the UI.

To deploy a task with its triggers:

{{< tabs "deploy" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
flyte.deploy(env)
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
flyte deploy -p <project> -d <domain> <file_with_tasks_and_triggers.py> env
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

{{< variant union >}}
{{< markdown >}}
Upon deploy, all triggers that are associated with a given task `T` will be automatically switched to apply to the version of `T` being deployed, except triggers [pinned to a task version](#pinning-a-trigger-to-a-task-version), which stay on their pinned version.
{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}
Upon deploy, all triggers that the task definition of a given task `T` declares will be automatically switched to apply to the version of `T` being deployed. The open-source Flyte backend ignores a trigger's `task_version`, so pinned triggers also switch to the deployed version.
{{< /markdown >}}
{{< /variant >}}

{{< variant union >}}
{{< markdown >}}
Deploying `T` deletes the triggers on `T` that its task definition doesn't reference, including ones defined elsewhere, such as in the UI.
{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}
If the task definition of `T` declares at least one trigger, deploying `T` deletes the triggers on `T` that it doesn't reference, including ones defined elsewhere, such as in the UI. If it declares no triggers, the deploy leaves the existing triggers on `T` in place, and they keep launching the version of `T` they were last deployed with.
{{< /markdown >}}
{{< /variant >}}

<!-- TODO
Add link to workflow deployment docs when available.
-->

{{< variant union >}}
{{< markdown >}}

## Pinning a trigger to a task version

Set `task_version` on a trigger to keep it on one version of its task while you deploy other versions. A pinned trigger can serve as a stable production entrypoint while CI keeps deploying pre-releases. Requires `flyte` 2.12.5 or later.

```python
import flyte

env = flyte.TaskEnvironment(name="ingest")

prod = flyte.Trigger(name="prod", automation=flyte.Cron("0 6 * * *"), task_version="v1.4.0")

@env.task(triggers=[prod])
async def entrypoint() -> None:
    ...
```

When you deploy another version of the task, the pinned trigger keeps launching the pinned version. The rest of the trigger's definition (automation, inputs, activation, and run settings) is still updated from your code on each deploy. Triggers without `task_version` keep following each deploy.

To promote or roll back, change `task_version` and deploy again. The pinned version must already be deployed for the task, or be the version you are deploying. Otherwise the deploy fails.

{{< /markdown >}}
{{< /variant >}}

## Activating and deactivating triggers

By default, triggers are automatically activated upon deployment (`auto_activate=True`).
Alternatively, you can set `auto_activate=False` to deploy inactive triggers.
An inactive trigger will not create runs until activated.

{{< code file="/unionai-examples/v2/user-guide/task-configuration/triggers/triggers.py" fragment="auto-activate-false" lang="python">}}

This trigger won't create runs until it is explicitly activated.
Activate it, or deactivate a trigger to stop it from creating new runs:

{{< tabs "activate" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
# Activate
flyte.remote.Trigger.update("custom_cron", "my_task_env.custom_task", active=True)

# Deactivate
flyte.remote.Trigger.update("custom_cron", "my_task_env.custom_task", active=False)
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
# Activate
flyte update trigger custom_cron my_task_env.custom_task --activate --project <project> --domain <domain>

# Deactivate
flyte update trigger custom_cron my_task_env.custom_task --deactivate --project <project> --domain <domain>
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

You can also view and manage your deployed triggers in the {{< key product_name >}} UI.

## Deleting triggers

{{< variant union >}}
{{< markdown >}}
To delete a trigger you no longer need, remove it from the task definition and deploy the task again.

Alternatively, delete it directly:
{{< /markdown >}}
{{< /variant >}}
{{< variant flyte >}}
{{< markdown >}}
To delete a trigger you no longer need, remove it from the task definition and deploy the task again. This works only while the task still declares at least one other trigger. If it was the task's only trigger, the redeploy doesn't delete it, and it keeps launching the version it was last deployed with.

To delete a task's only trigger, or to delete any trigger without redeploying, delete it directly:
{{< /markdown >}}
{{< /variant >}}

{{< tabs "delete" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
flyte.remote.Trigger.delete("custom_cron", "my_task_env.custom_task")
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}

```bash
flyte delete trigger custom_cron my_task_env.custom_task --project <project> --domain <domain>
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

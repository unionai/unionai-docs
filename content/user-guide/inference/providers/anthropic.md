---
title: Anthropic
description: "Call the Anthropic API and Claude models from Flyte tasks and apps: store your API key as a secret and use the anthropic Python SDK."
icon: cloud
weight: 3
variants: +flyte +union
keywords:
  - Anthropic API
  - Anthropic Flyte
  - Anthropic Union.ai
  - Anthropic API key
  - ANTHROPIC_API_KEY
  - Anthropic Python task
  - Claude
  - Claude API
---

# Anthropic

A Flyte task or app can call the [Anthropic API](https://platform.claude.com/docs/en/get-started) with the `anthropic` Python SDK and a key from your own account.

| Setting | Value |
|---|---|
| Python package | `anthropic` |
| API key | [API keys](https://platform.claude.com/settings/keys) |
| Environment variable | `ANTHROPIC_API_KEY` |

## Store your Anthropic API key

Run this command and paste the key at the prompt:

```bash
flyte create secret anthropic-api-key --project <your-project> --domain development
```

## Call Anthropic from a task

{{< code file="/unionai-examples/v2/user-guide/inference/providers/call_anthropic.py" fragment="task" lang="python" >}}

To retry rate limits, cache answers, and limit concurrency, see [Make provider calls reliable](./_index#make-provider-calls-reliable).

## Call Anthropic from an app

An `AppEnvironment` takes the same `secrets` argument, and the app reads the same environment variable. See [Call the provider from an app](./_index#call-the-provider-from-an-app).

Anthropic also has an OpenAI-compatible endpoint, which its docs describe as being for testing and comparing models, not production.

## Run Claude agents

To run an agent built with the Claude Agent SDK, use `flyteplugins-agents-claude`. See [Claude Agent SDK](../../../integrations/agents/claude-agent-sdk).

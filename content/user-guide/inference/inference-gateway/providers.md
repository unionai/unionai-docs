---
title: Providers
description: Add hosted model providers and self-hosted vLLM or SGLang models to the Inference Gateway.
icon: cloud
weight: 2
variants: -flyte +union
---

# Providers

A provider is a source of models behind the gateway: a hosted API such as OpenAI or Anthropic, or a model you serve yourself on Union with vLLM or SGLang. Callers address every model as `provider/model`, for example `openai/gpt-4.1-mini` or `anthropic/claude-sonnet-4-5`, so moving a workload between providers means changing one string.

## Add a hosted provider

1. Store the provider's API key as a Union secret:

   ```bash
   flyte create secret openai-api-key
   ```

   The command prompts for the value, so the key stays out of your shell history.

2. Open **Settings → Inference Gateway → Providers** and click **Add provider**.
3. Fill in the provider:

   | Field | Meaning |
   |---|---|
   | **Provider** | One of the providers you can add in the console, listed under [Supported providers](#supported-providers) below. |
   | **API key secret** | The Union secret that holds the API key, for example `openai-api-key`. |
   | **Models** | A comma-separated allowlist, for example `gpt-4.1, gpt-4.1-mini`. Leave it empty to allow every model. |
   | **Weight** | The load-balancing weight of the provider's API key among that provider's keys. The gateway gives each hosted provider one key, so the weight doesn't split traffic between providers. Defaults to `1`. |

When you add the provider, the gateway redeploys automatically to mount the new secret, and the provider shows **Deployed**. If that redeploy fails, the provider shows **Pending deploy** until you deploy the gateway again.

The secret is mounted on the gateway and stays in your data plane. The control plane never reads it, and the gateway's policy refers to it only by name.

The gateway meters hosted providers from its built-in price catalog, so budgets count their spend without any setup.

### Supported providers

In the console, you can add `openai`, `anthropic`, `bedrock`, `vertex`, `fireworks`, `typesafe`, and `gemini`.

The console also lists `azure`, `mistral`, `cohere`, `groq`, `deepseek`, `xai`, `perplexity`, `cerebras`, `openrouter`, `huggingface`, `nebius`, `sarvam`, `elevenlabs`, `runway`, and `wafer`, but greys them out, with the tooltip "Coming soon. Ask Union for access."

To call a provider directly from a task or app instead, without the gateway, see [Providers](../providers/_index) in the Inference section.

## Add a self-hosted model

You can put a model you serve on Union behind the gateway, next to hosted providers. Callers reach it with the same client, the same virtual keys, and the same guardrails.

1. Deploy the model as a [vLLM](../self-hosted-endpoints/vllm) or [SGLang](../self-hosted-endpoints/sglang) app on the gateway's cluster.
2. In **Settings → Inference Gateway → Providers**, click **Add provider** and choose **Union LLM (vLLM / SGLang app)**.
3. Fill in the provider:

   | Field | Meaning |
   |---|---|
   | **Serving app** | The vLLM or SGLang app. Only apps on the gateway's cluster are listed. |
   | **Model id** | The model the app serves (its `--served-model-name`). Filled in from the app when it records one. |
   | **Name** | The provider name, which callers use as the model prefix. |
   | **Cost** | USD per 1 million input tokens and per 1 million output tokens. |
   | **Answers decisions** | Lets callers send this app `POST /v1/decisions`. The model must support tool calling. See [Decisions](./decisions). |
   | **Weight** | Stored with the provider, but not sent to the gateway, so it has no effect. Defaults to `1`. |

A provider named `qwen` whose app serves `qwen3-8b` is called as `qwen/qwen3-8b`.

The gateway reaches the app over its cluster-local address, so no API key or public URL is involved. The app must be running when you add it.

> [!WARNING] Set a cost for self-hosted models you want to budget
> A self-hosted provider with no cost is treated as free: its calls never count against any virtual key's budget. To set one later, see [Change the budget price of a self-hosted model](#change-the-budget-price-of-a-self-hosted-model).

## See what a self-hosted model costs to run

The **Cost** of a self-hosted provider is the price budgets count its tokens at. It is the number you typed, not what the model costs you. The console measures that separately: what the serving app cost to run, divided by the tokens the gateway routed to it.

In **Settings → Inference Gateway → Providers**, a self-hosted provider shows a line under its cost, for example `actual cost $1.31 / 1M tokens`. Expand the provider's row for **Actual cost to run**, and choose a period of `24h`, `7d`, or `30d`.

| Figure | Meaning |
|---|---|
| **Actual cost per 1M tokens** | **App cost** divided by **Tokens served**, per 1 million tokens. |
| **GPU hours** | The GPU time the app reserved. Two GPUs for one hour is 2 GPU hours. |
| **App cost** | The app's share of the price of the nodes it ran on, for every hour it ran, busy or idle. |
| **Tokens served** | Input and output tokens the gateway routed to the app. |
| **GPUs busy** | The share of time the GPUs were doing any work. It is not how full they were, so the room to serve more is usually larger than this number suggests. |

The figures are measured from the app's usage. They are not an estimate.

What moves the cost per token:

- **Idle time.** The app costs the same whether it is serving or waiting. The less traffic it gets, the more each token costs.
- **Calls that skip the gateway.** Only tokens routed through this gateway are counted. If callers also reach the app directly, the cost per token reads higher than it is.
- **Providers that share an app.** Providers that serve from the same app show one figure: the app's cost divided by the tokens of all of them.

The period is counted in whole hours, up to the start of the current hour. It never starts before the provider was added, so a figure appears only once a whole clock hour has passed since then.

In two cases the console shows no cost per token:

- No tokens went through the gateway in the period.
- No price is known for an instance type the app ran on during the period. **GPU hours** still appear, without dollars.

The line and the **Actual cost to run** section appear only if you can view costs and the gateway's usage, which needs permission to manage its virtual keys (see [Usage](./usage)).

On [Self-Hosted Base](../../../deployment/selfhosted-base/_index), the actual cost isn't shown. You can still change the budget price.

## Change the budget price of a self-hosted model

To change the price budgets count a self-hosted model at, you need permission to manage the gateway.

1. In **Settings → Inference Gateway → Providers**, click the edit button next to the provider's cost.

   To start from what the model cost to run, expand the provider's row and click **Meter budgets at this cost** instead. The price is filled in with the actual cost per 1 million tokens, rounded up to the cent.

2. Enter the **Price per 1M tokens** in USD.

   To price input and output tokens separately, select **Set different prices for input and output tokens**.

3. Click **Save**.

The price applies to new requests. Spend already recorded doesn't change.

A price can't be removed once it is set. To make a priced provider free, add the app again under a new provider name and remove the old provider.

Hosted providers are metered from the gateway's price catalog, and their prices can't be changed.

## Remove a provider

Delete the provider in **Settings → Inference Gateway → Providers**. Virtual keys that list it can no longer reach its models; requests to them fail, or go to a fallback if the request names one.

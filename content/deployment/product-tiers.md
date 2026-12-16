---
title: Product tiers
description: Compare the Team and Enterprise plans for Union.ai, including pricing model, deployment options, limits, security, networking, and support.
icon: list-columns
weight: 6
variants: -flyte +union
---

# Product tiers

Union.ai has two plans, **Team** and **Enterprise**. Every self-service sign-up starts on Team.
To see your plan, go to **Settings → Plan & Invoices**.

For rates per action, vCPU, memory, and GPU, see [Union.ai pricing](https://www.union.ai/pricing).

| | Team | Enterprise |
|---|---|---|
| **For** | Teams taking AI from experiment to production | Organizations running mission-critical AI, ML, and agents across teams, regions, and clouds |
| **Price** | $950 per month minimum, credited to usage | Annual commit, credited to usage |
| **Get started** | [Create your account and organization](./sign-up/create-organization). Your first $950 of usage is free, with no card required. | [Talk to sales](https://www.union.ai/get-a-quote) |

## Compare plans

In the tables below, ✓ means included and – means not included.

### Commercial

| Feature | Team | Enterprise |
|---|---|---|
| How you pay | $950 monthly minimum, charged each billing month and issued back as a $950 usage credit. Unused credit expires at the end of the billing month. Renews automatically. | Annual commit, paid up front and fully credited. The rate card continues as overage after the commit is consumed. |
| Usage rates | The four published monthly ladders | One rate per meter (the bottom of each ladder), with no bands |
| Monthly action ceiling | None | None |
| Guided Install (one-time) | Standard $5,000, Advanced from $15,000 | Standard $5,000, Advanced from $15,000 |

### Deployment

| Feature | Team | Enterprise |
|---|---|---|
| [Self-Managed](./selfmanaged/_index): Union.ai runs the control plane, you run the data plane | ✓ | ✓ |
| [Union-Managed (formerly BYOC)](./byoc/_index): Union.ai runs the data plane in your cloud account | $500 per cluster per month | $500 per cluster per month, capped at $2,500 |
| [Self-Hosted Base](./selfhosted-base/_index): you run the whole platform in your own Kubernetes cluster, with a license key | 30-day trial key | By contract |
| Clouds | All regions, neoclouds, and hyperscalers | Any cloud |
| Marketplace commit drawdown | – | ✓ |

### Limits

| Feature | Team | Enterprise |
|---|---|---|
| Active clusters | 2 | Unlimited |
| Multi-region and multi-cloud on one control plane | – | ✓ |
| Concurrent actions | 10,000 | Custom |
| Fanout (actions per run) | 200,000 | Custom |
| Apps | ✓ | Custom |
| Deploys (task, app, and trigger deploy requests per second) | 10 by default | 200 by default |
| Run creation (run creation requests per second) | 50 by default | 1,000 by default |
| Runtime (action enqueue and watch requests per second) | 100 by default | 100,000 by default |
| Secrets per organization on Union-Managed data planes, not counting those Union.ai provisions | 100 | 1,000 by default |
| Named artifacts | Unlimited. Each version is billed as an action. | Unlimited. Each version is billed as an action. |
| Deploys (`inventory_rps`): requests per second to deploy tasks and triggers, and to create or update apps | 10 | 200 by default |
| Run creation (`create_run_rps`): requests per second to create runs, including tracked runs | 50 | 1,000 by default |
| Runtime (`runtime_rps`): requests per second to enqueue actions and watch them for updates | 100 | 100,000 by default |
| Tracked runs | Unlimited. Each finished action of a tracked run is billed at the action ladder's rates, counted on a separate ladder and invoice line. | Unlimited. Each finished action of a tracked run is billed at the action rate, on its own invoice line. |
| Retention | 30 days, with 60-day trends. Runs that finished longer ago are hidden, and stopped apps and inactive triggers last changed longer ago are hidden from lists. 30 days after that, they are deleted, along with the runs' actions and cache entries written longer ago. | Custom, contractual. Runs, stopped apps, and inactive triggers past it are hidden the same way. |
| Analytics data | Dashboards and trends read from an analytics copy of your runs, apps, and triggers. Anything deleted, whether by you or by retention, is removed from that copy within about a week. | Same as Team |
| Extended retention or deletion terms beyond 30 days | – | ✓ |

The Deploys, Run creation, and Runtime rate limits apply per organization.
The control plane refuses a request over its limit with `RESOURCE_EXHAUSTED`.

### Identity and security

| Feature | Team | Enterprise |
|---|---|---|
| Login | Federated login (Google and Microsoft) | Federated login (Google and Microsoft), SSO, SAML |
| HIPAA BAA | On request | On request |
| Zero-trust architecture | ✓ | ✓ |
| Managed secrets | ✓ | ✓ |
| Customer-owned secrets backend (Vault and similar) | – | ✓ |
| CMEK (customer-managed encryption keys) | – | ✓ |
| BYOK (bring your own key) | – | ✓ |

### Networking

| Feature | Team | Enterprise |
|---|---|---|
| Public endpoints | ✓ | ✓ |
| BYO-VPC | ✓ | ✓ |
| Private control-plane endpoint | – | ✓ |
| Proxy-only egress | – | ✓ |
| Private image mirror | – | ✓ |

### Platform

| Feature | Team | Enterprise |
|---|---|---|
| Pure-Python authoring | ✓ | ✓ |
| Reusable containers | ✓ | ✓ |
| Fast cold starts | ✓ | ✓ |
| Caching | ✓ | ✓ |
| Replay | ✓ | ✓ |
| Recover | ✓ | ✓ |
| Remote debugging | ✓ | ✓ |
| Remote image builds | ✓ | ✓ |
| Ray, Spark, and Dask plugins | ✓ | ✓ |
| Triggers | ✓ | ✓ |
| Queues | ✓ | ✓ |
| User management | ✓ | ✓ |
| Volumes | ✓ | ✓ |

### Enterprise only

| Feature | Team | Enterprise |
|---|---|---|
| [Cost Insights](../user-guide/costs) (preview): estimated cost by project, task, and run | – | ✓ |
| Custom cloud configuration | – | ✓ |
| Custom RBAC and namespace topology | – | ✓ |

### Support

| Feature | Team | Enterprise |
|---|---|---|
| Support plan | Standard: 12×5, Sev 1 in 4 business hours | Premier: 24×7 for Sev 1 and Sev 2, Sev 1 in 1 hour, shared engineer |
| Mission Critical support | – | Paid upgrade. See [Union.ai support](https://www.union.ai/support). |
| Control-plane availability | 99.9% SLA | 99.9% SLA |

## Your first month

A new organization starts with a 30-day Team trial: the $950 minimum is waived, and if Union.ai runs your clusters, so is the $500 fee per cluster.
You don't need a payment method during the trial.
See [Team trial](./sign-up/team-trial) for what's left, how to stay on Team, and what happens when the trial ends.

## Move to Enterprise

Talk to Union.ai when you scale past one team or past two clusters.
Also get in touch when security or procurement needs a private endpoint, CMEK, custom RBAC, retention beyond 30 days, or 24×7 support.
If your organization started on a Team trial, select **Talk to us** in **Settings → Plan & Invoices**, or [contact sales](https://www.union.ai/get-a-quote).

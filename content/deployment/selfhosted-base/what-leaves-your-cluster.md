---
title: What leaves your cluster
description: The connections Self-Hosted Base, its UI, and the Flyte SDK make outside your cluster, and how to turn off the SDK's error reporting.
icon: shield
weight: 10
variants: -flyte +union
---

# What leaves your cluster

Self-Hosted Base doesn't send usage, error reports, or telemetry. It runs no usage reporting, its server has no error reporting, and the chart turns off the UI's telemetry. The [Flyte SDK and CLI](#the-flyte-sdk-and-cli) are the exception: they report errors unless you turn it off.

## What Self-Hosted Base connects to

| Connection | When |
|---|---|
| The PostgreSQL database and the bucket you configure | Always. They're wherever you run them. |
| The container registries of the [images](./_index#images) it runs | When Kubernetes pulls an image: `ghcr.io` for Self-Hosted Base and the UI, `gcr.io/knative-releases` for Knative Serving with apps on, `docker.io` and `mirror.gcr.io` for the bundled database, bucket, BuildKit and registry, `quay.io` and `registry.k8s.io` for the chart's Prometheus, and the registries your task images are in. A [private mirror](./_index#images) keeps these pulls inside your network. |
| What you add | The services you point it at, such as your identity provider through your [authenticating proxy](./authentication), or your own Prometheus. |

## License keys

[License keys](./license-key) are verified offline, against Union.ai's public keys built into each release: Self-Hosted Base never contacts Union.ai to check one.

**Get a key**, in **Settings → License**, opens Union.ai's sign-up in your browser, with the installation's install ID in the address. That's the browser, not Self-Hosted Base, reaching Union.ai, and only when someone selects it. To send it to your own page instead, set `license.issueURL`.

## The Flyte SDK and CLI

The `flyte` SDK and CLI report errors, and counts of run and deploy operations, to Sentry (`sentry.io`), from wherever they run. [Telemetry](../selfmanaged/configuration/telemetry) says how to turn this off. The Self-Hosted Base chart has no `telemetry.enabled` setting: to turn it off in task pods, set `DO_NOT_TRACK=1` through the chart's `taskPods.extraEnv`.

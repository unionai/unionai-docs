---
title: Self-Hosted Base
description: Run Union.ai, its workflow services and UI, in your own Kubernetes cluster, installed with one Helm chart.
icon: box
weight: 4
variants: -flyte +union
---

# Self-Hosted Base

Self-Hosted Base runs Union.ai **in your own Kubernetes cluster**: the services that store and run your workflows, and the web UI. You install it with one Helm chart, `selfhosted-base`, and connect it to a PostgreSQL database and an object storage bucket. Nothing runs in Union.ai's cloud. Use it to evaluate Union.ai on infrastructure you control, or for a team that wants everything in its own cluster.

## What runs

| Component | What it does |
|---|---|
| **Self-Hosted Base** | Runs your workflows: it stores runs, projects, users, and their permissions, launches each task as a pod, and serves the API that the SDK and CLI use. |
| **The UI** | The Union.ai web app, in the same pod as Self-Hosted Base and served by it at `/v2`. |
| **Node agent** | One per node: mounts [Union Volumes](../../user-guide/tasks/task-programming/volumes/_index) (shared, persistent storage for tasks) into task pods. |

Users, the SDK, and the CLI reach the UI, the API, and sign-in through one port, `80`; the other [ports](./operations#ports) are for traffic inside the cluster. Task pods run in the namespace you install Self-Hosted Base into.

Some features need more components, which the chart can run for you: Knative Serving and a gateway for [apps](./apps), BuildKit and a registry for the [image builder](./image-builder), and Prometheus for [task metrics](./metrics). See [Add-ons](#add-ons).

## Images

The chart pulls three public images from GitHub's container registry, tagged with the chart's `appVersion`. Each Union.ai release publishes them for amd64 and arm64:

| Image | Chart value |
|---|---|
| `ghcr.io/unionai/selfhosted-base-server` | `image.repository` |
| `ghcr.io/unionai/selfhosted-base-console` | `console.image.repository` |
| `ghcr.io/unionai/envoy` (only with apps on) | `serving.gateway.envoy.image.repository` |

With apps on, the chart also runs Knative Serving from `gcr.io/knative-releases` images pinned by digest, unless you set `serving.knative.install: false`. See [Apps](./apps#1-knative-serving).

With the [image builder](./image-builder), task pods also pull `ghcr.io/unionai/imagebuilder/build-image` and `frontend-v2`. [`flyte start onebox`](./try-locally) runs a different image, `ghcr.io/unionai/onebox`, with the server and UI images preloaded; its add-ons and image builds pull the rest when they need them.

For an airgapped install or a private mirror, copy each image with all its architectures, point these values at your copies, and add the mirror's pull secret to `imagePullSecrets` if it needs one.

## What you provide

| Requirement | Configuration |
|---|---|
| A PostgreSQL database, and a user that owns it | `database.host`, `database.name`, `database.user`, and the password in `database.existingSecret` |
| An object storage bucket | `storage.type`, `storage.bucket`, and the bucket's credentials |
| A license key | Added in the UI, or `license.existingSecret`; see [License key](./license-key) |

The bucket can be in Amazon S3, Google Cloud Storage (`storage.type: gcs`), Azure Blob Storage (`azure`), or an S3-compatible store such as MinIO, Cloudflare R2, or Ceph (`s3`). It needs a CORS rule for the UI; see [Bucket CORS](#bucket-cors).

Before you give anyone else access, put an authenticating proxy in front of Self-Hosted Base and turn on role-based access control; see [Authentication](./authentication) and [Authorization](./authorization).

Everything else has a working default. Self-Hosted Base creates its tables on first start and upgrades them on every upgrade.

## Minimum requirements

| | Minimum |
|---|---|
| Kubernetes | 1.28 or later. On GKE, a Standard cluster: Autopilot isn't supported. |
| Cluster capacity | 4 CPUs and 8 GiB of memory to spare across the nodes that accept pods, for Self-Hosted Base, the UI, and a few task pods. Your tasks need room of their own beyond that. |
| Self-Hosted Base | One pod, requesting 1 CPU and 2 GiB of memory (the chart's default). That starts 128 runs a second and runs 500 tasks at once, or 4,000 with the task limit raised; see [Sizing](./sizing). |
| PostgreSQL | A connection limit above `database.maxOpenConnections`, which is 40 by default. Beyond an evaluation, use a managed database such as Amazon RDS or Cloud SQL. |
| On your machine | Docker with 4 CPUs and 8 GB of memory, to [try Union.ai locally](./try-locally). |

`flyte install selfhosted-base --preflight-only` checks the Kubernetes version and the cluster's capacity, along with permissions and the database secret; see [Install with the CLI](./kubernetes#install-with-the-cli).

## Bucket CORS

The UI reads some objects straight from the bucket, through presigned URLs: a task's code in the Code tab, and downloads. The browser allows that only if the bucket sends CORS headers for the UI's origin, so give the bucket a CORS rule that allows `GET` and `HEAD` from `https://<host>`, the address your users open. Each guide shows how for its store. Without it, the Code tab shows "We're having trouble loading the code" and the browser's console reports `blocked by CORS policy`.

## Add-ons

Five features need components beside Self-Hosted Base. The chart can run three of them for you; Self-Hosted Base starts without any of them and never waits for them:

| Feature | Needs | Chart value | Page |
|---|---|---|---|
| Logs of finished tasks | A log shipper (fluent-bit) writing to the bucket | None: you install it | [Task logs](./logs) |
| The Metrics tab | Prometheus with cAdvisor and kube-state-metrics | `prometheus.enabled`, or your own in `metrics.prometheusURL` | [Task metrics](./metrics) |
| Alerts and a health dashboard for Self-Hosted Base | Prometheus Operator, kube-state-metrics, and Grafana | None: you install them | [Monitoring](./monitoring) |
| Building images in the cluster | BuildKit and a registry | `imageBuilder.bundled.enabled` (evaluation only), or your own | [Image builder](./image-builder) |
| Apps and LLM gateways | Knative Serving and a gateway | `serving.enabled` | [Apps and LLM gateways](./apps) |

The Logs tab streams logs of running tasks without any add-on.

## Limitations

- Self-Hosted Base runs as a single replica, without high availability.
- Tasks run only in the cluster Self-Hosted Base is installed in.
- The dashboards' queue panels show no data.

## License

Self-Hosted Base is under the [Union License](https://www.union.ai/licensing/union-license). The license is in the chart (`LICENSE`, with Union.ai's copyright in `NOTICE`). The Self-Hosted Base image has it in `/usr/share/doc/onebox/`, and the image `flyte start onebox` runs has it in `/onebox/licenses/`, beside the notices for the third-party software they include.

## Choose a guide

For a proof of concept, start with [Try Union.ai on your machine](./try-locally): one command, `flyte start onebox`, runs everything in one Docker container on your laptop, with nothing to set up first. [Move to a cluster](./try-locally#move-to-a-cluster) says what carries over when you're ready.

To install Self-Hosted Base on a Kubernetes cluster, `flyte install selfhosted-base` checks the cluster, asks for the database and bucket, and installs the chart; see [Install with the CLI](./kubernetes#install-with-the-cli). For each step by hand, use the guide for [Amazon EKS](./eks), [Google GKE](./gke), or [any other Kubernetes cluster](./kubernetes). Then decide who can reach it and what they can do: [Authentication](./authentication) and [Authorization](./authorization). [Install the chart on k3d](./local-k3d) runs the same chart in a local k3d cluster, for testing the chart itself.

Once it's installed, add a [license key](./license-key), size it for your workload with [Sizing](./sizing), and see [Operations](./operations) for ports, certificates, upgrades and versions, and uninstalling. [What leaves your cluster](./what-leaves-your-cluster) lists the connections it makes outside the cluster, for a restricted network.

{{< subpage-cards >}}

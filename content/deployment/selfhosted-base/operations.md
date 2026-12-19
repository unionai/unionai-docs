---
title: Operations
description: Ports, a private CA, extra mounts and proxies, VS Code debugging, upgrades and versions, and uninstalling Self-Hosted Base.
icon: gear
weight: 10
variants: -flyte +union
---

# Operations

Run Self-Hosted Base day to day: the ports it serves, certificates and mounts it trusts, VS Code debugging, upgrades, and uninstalling.

## Ports

| Service port | Who calls it |
|---|---|
| `80` | Users, the SDK, and the CLI: the UI, the API, and sign-in. Put your authenticating proxy in front of this port. |
| `8082` | Task pods, to start and track the tasks they call. In-cluster only. |
| `15606` | Task workers that [reuse a running container](../../user-guide/tasks/task-configuration/reusable-containers) across tasks. In-cluster only. |
| `9443` | The Kubernetes API server, calling Self-Hosted Base's webhook that adds secrets to task pods. |
| `8083` | With [apps](./apps) on: the apps gateway, asking Self-Hosted Base who may call an app. Only the gateway. |

## A private CA, extra mounts and proxies

`caBundle` names a ConfigMap (`caBundle.configMap`) or Secret (`caBundle.secret`) key holding a PEM bundle that Self-Hosted Base, the UI, and every task pod trust: for an S3 endpoint, database, identity provider, or registry signed by a private CA. It replaces the system trust store (`SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`, `AWS_CA_BUNDLE`, and others), so include the public roots if anything is reached over the internet:

```shell
cat /etc/ssl/certs/ca-certificates.crt corp-ca.pem > ca-bundle.pem
kubectl -n union create configmap ca-bundle --from-file=ca-bundle.pem
helm upgrade selfhosted-base unionai/selfhosted-base -n union -f values.yaml --set caBundle.configMap=ca-bundle
```

`extraVolumes` and `extraVolumeMounts` add volumes to the Self-Hosted Base container. Task pods get theirs from `taskPods.extraVolumes`, `taskPods.extraVolumeMounts`, and `taskPods.extraEnv`, for example an outbound proxy's `HTTPS_PROXY` and `NO_PROXY`, or a shared dataset. These task-pod settings, and `caBundle`, apply to every task, image builds included. A task's own `pod_template` applies on top of them.

## Debug in VS Code

The **Debug** button reruns a task with a VS Code server in its pod, and **Open VS Code** opens it through Self-Hosted Base. It needs no add-on, but:

- Opening it needs permission to run in the project (the contributor role with authorization on), since the server runs code with the task's credentials.
- Your proxy must pass websockets through. oauth2-proxy and the AWS ALB do by default; so do most Gateway API implementations.
- The task needs memory for VS Code as well as its own work: a task limited to 256Mi is killed while VS Code starts. 2Gi is plenty.

## Upgrade

```shell
helm upgrade selfhosted-base unionai/selfhosted-base -n union -f values.yaml
```

Self-Hosted Base runs one replica and migrates the database on start, so an upgrade restarts it: the UI and API are unavailable until the new pod is ready.

Releases are numbered by year, month and release, such as `2026.12.3`. The chart's version and its `appVersion` are the same, and the Self-Hosted Base, UI and Envoy images are tagged with it. Run `helm repo update` first: without `--version`, `helm upgrade` installs the newest chart Helm knows of. To upgrade to a specific newer release, pass `--version <version>`. The chart's [release notes](https://github.com/unionai/helm-charts/blob/main/charts/selfhosted-base/RELEASE.md) list what each release changes.

## Uninstall

```shell
helm uninstall selfhosted-base -n union
```

The chart installs the pod admission webhook's `MutatingWebhookConfiguration` and its serving certificate, so `helm uninstall` removes them. What Self-Hosted Base created while running, such as task pods, apps, and secrets, stays until you delete the namespace. Helm never deletes the Knative CRDs the chart installed. The database and the bucket are yours and are left as they are.

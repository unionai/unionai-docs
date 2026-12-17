---
title: Red Hat OpenShift
description: Install the data plane Helm chart on a Red Hat OpenShift cluster with the OpenShift values overlay.
icon: boxes
weight: 4
variants: -flyte +union
---

# Deploy the data plane on Red Hat OpenShift

On Red Hat OpenShift, you install the data plane with Helm, following [Deploy the data plane](./_index), and add the chart's OpenShift overlay, `values.openshift.yaml`, on top of your provider's values file. To connect an OpenShift cluster from the Union.ai UI instead, where the **Other** provider is turned on (early access), see [Red Hat OpenShift](../other#red-hat-openshift) on Prepare other infrastructure.

## Prerequisites

* Everything listed under [Assumptions](./_index#assumptions) and [Prerequisites](./_index#prerequisites) on the Deploy the data plane page.
* The `oc` CLI, logged in to your cluster with rights to create SecurityContextConstraints (SCCs) and the RBAC that grants them, unless you reuse SCCs that already exist (see [Use existing SCCs](#use-existing-sccs)).
* `dataplane` chart 2026.8.2 or later. That is the first release with `values.openshift.yaml`.
* Nodes that support Kubernetes user namespaces for pods (`hostUsers: false`). The overlay runs BuildKit in its own user namespace, so it needs that support. Check that your OpenShift release supports it before you install.

## Install with the OpenShift overlay

Follow [Deploy the data plane](./_index), with two changes:

1. In step 4, download `values.openshift.yaml` along with your provider's values file, from the same location.
2. In step 5, pass `-f values.openshift.yaml` after `-f <VALUES_FILE>`. Helm applies values files in order, so the overlay must come after your provider's file. To change something the overlay sets, such as the settings in [Use existing SCCs](#use-existing-sccs) and [Volumes and SELinux](#volumes-and-selinux), put it in a values file of your own and pass that last.

## What the overlay changes

Compared with the chart's defaults, `values.openshift.yaml`:

* Creates an SCC and its RBAC for the image builder's BuildKit, runs BuildKit rootless in its own user namespace (`hostUsers: false`, which needs the node support listed in [Prerequisites](#prerequisites)), and gives it a dedicated `union-imagebuilder` service account.
* Creates an SCC and its RBAC for the Kourier gateway that app serving uses.
* Turns off the Helm hook annotations on the `KnativeServing` resource (`serving.knativeServingHook.enabled: false`).
* Sets task pods' working directory to `/tmp`.
* Moves Fluent Bit's tail database onto an `emptyDir` volume.
* Keeps the mount broker off (`uvolMountBroker.enabled: false`). See [Volumes and SELinux](#volumes-and-selinux).

The overlay sets no UID, GID, or SELinux category values, because OpenShift allocates them per namespace. Set them in your own values file only if your cluster requires them.

### Use existing SCCs

To reuse SCCs that already exist on the cluster instead of letting the chart create them, set in your values file:

* For BuildKit: `imageBuilder.buildkit.openShift.securityContextConstraints.create: false` and `imageBuilder.buildkit.openShift.securityContextConstraints.existingName` to the SCC's name.
* For the Kourier gateway: `serving.openShift.kourierGatewayScc.create: false` and `serving.openShift.kourierGatewayScc.name` to the SCC's name.

## Check BuildKit after the install

The chart repository's [`validate_rootless_buildkit.sh`](https://github.com/unionai/helm-charts/blob/main/scripts/validate_rootless_buildkit.sh) script checks the BuildKit deployment's rollout, its service endpoint, its rootless security context, its SCC access, and its workers' readiness. Run it with `KUBECTL_BIN=oc` and `NAMESPACE` set to the data plane's namespace. Set `TARGET_IMAGE` to a path in your registry to also run a build-and-push smoke test.

## Volumes and SELinux

[Volumes](../configuration/volumes) mount through the mount broker, and the overlay keeps the broker off: it is a privileged DaemonSet, and the chart ships no SCC for it, so OpenShift would refuse its pods. With the overlay as shipped, tasks can't mount Volumes.

To use Volumes on OpenShift, you need chart 2026.9.6 or later (the first release with the `selinuxTaskPods` keys) and both of these:

* Set `uvolMountBroker.enabled: true` together with an SCC you provide that grants the broker's service account privileged access.
* Turn on `selinuxTaskPods`. RHCOS nodes enforce SELinux, and on them the kernel refuses a confined task container the descriptor the broker passes it, so the Volume can't be mounted. Set both `config.core.webhook.selinuxTaskPods.enabled` and `flytepropellerwebhook.webhook.webhooks.selinuxTaskPods.enabled` to `true`. A webhook then gives an SELinux type (`spc_t` by default) to only the containers that mount a broker channel, in pods that `[[flyteplugins.union.io.allow_volumes|allow_volumes()]]` labels. Those task pods must still pass OpenShift's SCC admission with that type. The default `restricted-v2` SCC fixes each pod's SELinux context, and the chart ships no SCC for task pods, so you may need to let your task service accounts use an SCC that allows the type.

The `spc_t` type relaxes those containers' SELinux confinement, and Pod Security Admission's `baseline` profile rejects the resulting pods. Review it with your security team before you turn it on.

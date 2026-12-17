---
title: Union-Managed deployment
description: Union.ai builds and manages the data plane infrastructure inside your cloud account; you supply the account.
icon: cloud-check
weight: 2
variants: -flyte +union
---

# Union-Managed deployment

In a Union-Managed deployment (formerly BYOC, Bring Your Own Cloud), Union.ai manages the data plane infrastructure in your cloud account.
You provide the cloud account; Union.ai builds the network and Kubernetes cluster in it and handles cluster operations, upgrades, and monitoring.

Your code, container images, logs, and runtime task inputs and outputs remain in your data plane.
The Union.ai control plane orchestrates workflow execution and stores orchestration metadata.
This metadata includes task, run, app, and reusable-environment definitions, run state, and error messages.
Definitions can contain default input values, environment variables, and app inputs as plain text.
Error messages may include data from Python tracebacks.
See [Architecture](../../user-guide/get-started/core-concepts/architecture) and [Where your data lives](../../user-guide/get-started/core-concepts/where-data-lives) for details.

## Getting started

Set up your data plane with the **Add a cluster** wizard in the Union.ai console. See the page for your cloud:

- [AWS](./data-plane-setup-on-aws)
- [GCP](./data-plane-setup-on-gcp)
- [Azure](./data-plane-setup-on-azure)

## How Union.ai builds and maintains your cluster

Union.ai's control plane provisions your data plane with infrastructure-as-code, applied against your cloud account: the Kubernetes cluster and its node pools, the object store, the container registry, and, on AWS and GCP, the identities the data plane uses.
On Azure, the setup script you run creates those identities and their role assignments instead (see [Azure](./data-plane-setup-on-azure)).
Union.ai then installs the data plane, including the Union.ai operator.
The control plane re-runs the same provisioning to apply infrastructure changes, such as new instance types or new versions of platform components, so upgrades are handled for you.
On Azure, Union.ai's provisioning can't assign roles, so a change that needs a new role assignment waits until you run the setup script again.

On a data plane that the wizard creates, Union.ai's platform services, such as the operator, run on a separate system node pool. The image builder runs on a node pool of its own, and your tasks and apps run on their own CPU and GPU node pools.
This layout is set when Union.ai builds the data plane. On an older data plane, whether built with the wizard or the [legacy setup](./legacy/_index), the platform services may run on the same autoscaled CPU node pool as your CPU tasks and apps.
The size you choose in the wizard sets how far the node pools for your tasks and apps can grow: see **Cluster sizes** for [AWS](./data-plane-setup-on-aws#cluster-sizes), [GCP](./data-plane-setup-on-gcp#cluster-sizes), and [Azure](./data-plane-setup-on-azure#cluster-sizes). GPU node pools scale down to zero when no task needs them.

## Additional configuration

- [Task access to cloud resources](./task-access-to-cloud-resources) for giving your tasks access to your own buckets, secrets, and other cloud resources
- [Data retention policy](./data-retention-policy) for controlling stored data lifecycle
- [Single sign-on setup](./single-sign-on-setup/_index) for OAuth2/OIDC-based authentication
- [Multi-cluster and multi-cloud](./multi-cluster) for running several clusters, in different accounts or clouds

## Legacy setup

If your data plane wasn't created with the **Add a cluster** wizard, see [Legacy setup](./legacy/_index) for the instructions it was set up with: granting Union.ai access to your cloud account, configuring the data plane, and connecting cloud resources on AWS, GCP, and Azure.

{{< subpage-cards >}}

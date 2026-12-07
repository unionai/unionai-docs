---
title: Operations and cost responsibility
description: Where Union.ai's responsibility for the platform ends and yours for workload sizing and configuration begins, with a focus on compute cost.
icon: cash-coin
weight: 6
variants: -flyte +union
---

# Operations and cost responsibility

Union.ai runs the platform your workflows run on. You decide what runs on it and how much compute each piece of work requests. This page sets out where Union.ai's responsibility ends and yours begins, with most of the detail on compute efficiency and cost. For security controls such as encryption, IAM, secrets, and network, see the [shared responsibility model](./shared-responsibility).

## Union.ai's responsibilities

Union.ai is responsible for the platform:

- Operating the control plane, which has a 99.9% availability SLA. The SLA covers the control plane only, and full SLA terms are in your agreement. See [Product tiers](../../deployment/product-tiers).
- In [Union-Managed (formerly BYOC)](../../deployment/byoc/_index) deployments, building the data plane network and Kubernetes cluster in your cloud account, and handling cluster operations, upgrades, monitoring, and patching. Patching follows [Vulnerability management](./vulnerability-management).
- Provisioning node pools and scaling them within the limits set for your cluster. GPU node pools scale down to zero when no task needs them, unless a minimum node count is set for the pool.
- Retrying tasks that fail for infrastructure reasons, such as node loss or spot preemption. Union.ai retries these even when a task sets no retries, up to a platform limit. Each of these retries still counts as an attempt against the task's `retries`, so a task preempted twice has two fewer retries left for failures in its own code. See [Retries and timeouts](../../user-guide/tasks/task-configuration/retries-and-timeouts).
- Deploying and configuring Union.ai's own platform services on nodes in your cluster. Their cost shows as **System** on the [Costs](../../user-guide/costs) page.
- Showing where compute goes. On the Enterprise plan, the Costs page (in preview) shows cost, idle capacity, utilization, and unused cost from the organization down to individual runs and actions.

## Your responsibilities

You're responsible for what runs on the platform:

- Your code, container images, and data.
- [Resource requests](../../user-guide/tasks/task-configuration/resources) for each task: CPU, memory, GPU, and disk. These requests decide how many pods fit on a node, so they drive most of the compute bill.
- Configuration that changes cost or placement:
  - [Caching](../../user-guide/tasks/task-configuration/caching), which is off by default except for shell and code sandbox tasks.
  - Spot instances, through `interruptible=True`. Set `retries` with room for preemptions as well as code failures. See [Interruptible tasks and queues](../../user-guide/tasks/task-configuration/interruptible-tasks-and-queues).
  - [Reusable container](../../user-guide/tasks/task-configuration/reusable-containers) settings.
  - Retries for your own task logic.
  - Node affinity, node selectors, tolerations, and [pod template](../../user-guide/tasks/task-configuration/pod-templates) overrides that your teams add.
- Guardrails: default requests and per-task resource ceilings for each project and domain (the `task_resource` [settings](../../user-guide/get-started/core-concepts/settings)), and [per-queue resource caps](../../user-guide/clusters-and-queues/resource-caps-and-scheduling).
- Watching for runs that stall or fail repeatedly, and stopping them.
- Your cloud account, the bill for the infrastructure in it, and any billing alerts on it.

## Compute efficiency and cost

Union.ai makes the infrastructure efficient through scheduling, autoscaling, scale-down, and infrastructure retries. The Costs page shows which workloads waste compute. Workload sizing stays with you, because only your teams know what a task needs. A task that requests 64 GiB of memory but peaks at 4 GiB holds that capacity on every run until someone changes the request. The Costs page shows the difference as unused cost.

The table below describes Union-Managed deployments. In Self-Managed deployments, you provision and scale node pools. See [How responsibility changes by deployment model](#how-responsibility-changes-by-deployment-model).

| Area | Union.ai | Customer |
|---|---|---|
| Cluster and node pools | Provisions and autoscales node pools. Scales GPU pools to zero when idle, unless a minimum is set. | Picks a [cluster size](../../deployment/byoc/data-plane-setup-on-aws#cluster-sizes) at setup, which can't be changed after launch, or agrees size limits and instance types with Union.ai. |
| Task sizing | Applies a platform default when a task sets no resources. Shows unused requested capacity per task on the Costs page. | Sets CPU, memory, GPU, and disk requests per task. Overrides the platform default per project and domain. |
| Packing and placement | Places pods on worker nodes. | Steers placement with pod templates (affinity, node selectors, tolerations) when needed, and owns those overrides. |
| Cost-saving features | Builds and supports caching, spot instances, and reusable containers. | Opts in per task or environment. |
| Spend visibility | Provides the Costs page (Enterprise plan, preview). | Reviews it and acts on what it shows. |

## How responsibility changes by deployment model

| Area | Union-Managed | Self-Managed |
|---|---|---|
| Control plane | Union.ai | Union.ai |
| Data plane cluster, upgrades, and patching | Union.ai | Customer |
| Node pools and monitoring | Union.ai | Customer, with Union.ai guidance |
| Cloud account and bill | Customer | Customer |
| Workload sizing and configuration | Customer | Customer |

Self-Hosted Base deployments, where you run all of Union.ai in your own Kubernetes cluster, are outside the scope of this page. See [Self-Hosted Base](./shared-responsibility#self-hosted-base) in the shared responsibility model.

## Verification

### Operations and cost responsibility

**Reviewer focus:** Confirm that the boundary between platform operations (Union.ai) and workload sizing and configuration (customer) is clearly defined for each deployment model.

**How to verify:**

This is a reference for assigning ownership of operational and cost questions, not a claim requiring active proof. To see the customer side in practice, open the [Costs](../../user-guide/costs) page and compare a task's requested resources with its utilization and unused cost.

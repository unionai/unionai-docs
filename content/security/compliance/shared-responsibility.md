---
title: Shared responsibility model
description: Who owns which part of the stack in Self-Managed, Union-Managed, and Self-Hosted Base deployments.
icon: people
weight: 5
variants: -flyte +union
---

# Shared responsibility model

This page covers security controls. For platform operations, workload sizing, and compute cost, see [Operations and cost responsibility](./operations-and-cost).

## Self-Managed

In Self-Managed deployments, the customer owns and operates the data plane infrastructure, while Union.ai manages the control plane. The following table defines the responsibility boundary.

| Area | Union.ai | Customer |
|---|---|---|
| Control plane security | Full ownership | N/A |
| Data plane infrastructure | Guidance and tooling | Provisioning and maintenance |
| Data encryption at rest | Default cloud encryption | Optional CMK configuration |
| Network security (tunnel) | Tunnel management | Firewall and VPC configuration |
| IAM roles and policies | Role templates and documentation | Role creation and binding |
| Secrets management | API and relay infrastructure | Backend selection and secret values |
| Access control | RBAC framework | Role assignment and policy |
| Compliance documentation | SOC 2 report, Trust Center | Customer-specific attestations |

## Union-Managed shifts

In Union-Managed deployments, Union.ai assumes additional operational responsibility for the data plane Kubernetes cluster while the customer retains ownership of the cloud account.

| Area | Self-Managed | Union-Managed |
|---|---|---|
| Data plane Kubernetes cluster | Customer | Union.ai |
| Cloud account | Customer | Customer |
| VPC and network | Customer | Union.ai |
| IAM role provisioning | Customer | Union.ai |
| Secrets management | Customer (backend + values) | Union.ai (default backend) + Customer (values) |
| Network security | Union.ai (tunnel) + Customer (firewall/VPC) | Union.ai (tunnel + VPC) |

For the deployment-model summary, see the [security overview](../_index).

## Self-Hosted Base

In [Self-Hosted Base](../../deployment/selfhosted-base/_index) deployments, the customer runs all of Union.ai in their own Kubernetes cluster. The customer provides and operates the cluster, its PostgreSQL database and object storage, the network, authentication, and access control. Nothing runs in Union.ai's cloud.

## Verification

### Shared responsibility model

**Reviewer focus:** Confirm that the responsibility boundaries are clearly defined and that the Union-Managed model correctly reflects the shifted responsibilities.

**How to verify:**

This is a reference table for risk assessment, not a claim requiring active proof. Use it to map security questions to the responsible party for each deployment model.

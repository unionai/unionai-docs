---
title: Zero Trust security
description: Union's Zero Trust model, in which customer data, code, and secrets stay in the customer's own data plane.
icon: shield-check
weight: 6
variants: -flyte +union
top_menu: true
---

# Zero Trust security

Union.ai is built on a **Zero Trust security** model: no component is trusted by default, every request is authenticated and authorized, and customer data, code, and secrets stay in the customer's own data plane and never enter Union.ai's infrastructure.
In [Self-Hosted Base](#deployment-models) deployments, requests are authenticated and authorized only once you put an authenticating proxy in front of it and turn on role-based access control.
This section provides a comprehensive overview of that model (Union.ai's security architecture, practices, and compliance posture) for enterprise security professionals evaluating the platform.
Beyond describing the model, it provides concrete verification steps so that reviewers can independently confirm each claim against a running system.

> **Zero Trust, in one line:** No customer data, code, or logs ever touch Union.ai's control plane. Not in flight. Not at rest. Not ever.

The exception is [Union On-Demand Compute](../user-guide/clusters-and-queues/on-demand#data-security), where Union.ai runs the compute and stores your organization's secrets and logs.

## Overview

**[Architecture](./architecture/_index)**
In Union-Managed and Self-Managed deployments, the system is divided into a control plane hosted by Union.ai and a data plane hosted on the customer's infrastructure.
In Self-Managed deployments, the only connection between the two planes is an outbound-only route from the data plane to the control plane that carries orchestration metadata.
Union-Managed deployments add a management connection from Union.ai to the customer's Kubernetes API.
Enterprise customers can further restrict the client-to-data-plane path with the [Sovereign Data Plane](./architecture/sovereign-data-plane) option.
No inbound firewall rules are required on the customer's external network perimeter under either configuration.

**[Data protection](./data-protection/_index)**
No customer data ever transits Union.ai's control plane. In Union-Managed and Self-Managed deployments, workflow inputs and outputs, code bundles, secret writes, logs, reports, and auxiliary UI traffic are served directly from the customer's data plane through the Direct-to-Data-Plane tunnel. An Envoy router inside the customer's cluster authenticates each request. The data plane's `dataproxy` service then enforces RBAC by asking the control plane's authorizer, which receives the caller's identity and the requested action, not customer data.
The control plane holds orchestration metadata only (run IDs, schedules, phase transitions, task definitions, error messages, and the RBAC graph), always encrypted at rest.

**[Identity and access](./identity-and-access/_index)**
In Union-Managed and Self-Managed deployments, authentication is done via OIDC/SSO, API keys, and service accounts, and role-based access control enforces least-privilege.
Self-Hosted Base relies on an authenticating proxy you provide, and its role-based access control is off until you turn it on.
No customer data transits Union.ai's control plane, and secret values cannot be read back through the API.
In Union-Managed and Self-Managed deployments, Union.ai personnel who hold a role in a customer's tenant see what that role authorizes, served from the customer's data plane and subject to the same RBAC and audit logging as any other user.
See [Human access controls](./identity-and-access/human-access) for what that access covers in each deployment model.

**[Compliance and governance](./compliance/_index)**
Union.ai is SOC 2 Type II certified for Security, Availability, and Processing Integrity, with practices aligned to ISO 27001 and CIS benchmarks.
The platform is designed to meet HIPAA requirements.
Details are available in the Public Trust Center at [trust.union.ai](https://trust.union.ai).
This includes organizational security practices, vulnerability management, and a shared responsibility model.

## Deployment models

Union.ai offers three deployment models. Union-Managed and Self-Managed share the same control plane / data plane architecture and security controls described in this section.

In **Union-Managed** deployments (formerly BYOC), Union.ai builds and manages the data plane in the customer's cloud account. See [Private connectivity](./architecture/private-connectivity) for how Union.ai reaches the cluster.
Union.ai handles upgrades, monitoring, and provisioning, while maintaining strict separation from customer data, secrets, and logs.

In **Self-Managed** deployments, the customer operates their data plane independently.
The customer is responsible for all aspects of data plane management, including upgrades, monitoring, and provisioning.
Union.ai has no infrastructure access to the customer's data plane: no IAM roles, no VPN, no SSH keys, and no management connection to its Kubernetes API.
The data plane opens an outbound direct gRPC connection to the control plane, which carries orchestration metadata.
Under the default tier, it also opens the outbound [Direct-to-Data-Plane tunnel](./architecture/network#direct-to-data-plane-tunnel), through which clients reach the data plane.

In **[Self-Hosted Base](../deployment/selfhosted-base/_index)** deployments, the customer runs all of Union.ai in their own Kubernetes cluster: one pod runs the services that store and run workflows, and the UI.
Nothing runs in Union.ai's cloud.
License keys are verified offline, against Union.ai's public keys built into each release, so nothing is sent to Union.ai.
By default, Self-Hosted Base doesn't sign anyone in, its role-based access control is off, and every request is allowed.
Before more than one person uses it, put an [authenticating proxy](../deployment/selfhosted-base/authentication) in front of it and turn on [role-based access control](../deployment/selfhosted-base/authorization).

In Union-Managed and Self-Managed deployments, Enterprise customers can elect the [Sovereign Data Plane](./architecture/sovereign-data-plane) tier, under which the client-to-data-plane path runs through a customer-managed internal load balancer reachable only from the corporate VPN: no third-party network on the path, and no client route into the data plane from outside the customer's corporate network.

{{< subpage-cards >}}

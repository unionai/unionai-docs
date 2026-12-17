---
title: Secrets management
description: How secret values stay in customer infrastructure behind a write-only API that never returns them.
icon: safe
weight: 4
variants: -flyte +union
---

# Secrets management

Union.ai's secrets management system stores secret values exclusively within the customer's infrastructure and exposes them through a write-only API: there is no endpoint that returns a secret value. The `GetSecret` RPC returns only metadata (name, scope, creation time, cluster presence status); Get, List, and Delete operations never expose the value. Secret writes go directly to the data plane through the Direct-to-Data-Plane tunnel, so secret values never transit the control plane. Compromising a user account or the control plane API yields no path to read secret values back.

## Backends

| Backend | Storage Location | Default |
|---|---|---|
| Kubernetes Secrets | Kubernetes etcd on customer cluster | Self-Managed default |
| AWS Secrets Manager | AWS-managed service | Union-Managed default (AWS) |
| GCP Secret Manager | GCP-managed service | Union-Managed default (GCP) |
| Azure Key Vault | Azure-managed service | Union-Managed default (Azure) |

All four backends are available regardless of deployment model. The choice of backend is a deployment configuration on the data plane operator. Each backend integrates with its cloud provider's native encryption and access control mechanisms.

## Secret lifecycle

**Creation:** When a user creates a secret via the UI or CLI, the value is sent directly to the data plane's secrets backend over the client-to-data-plane channel -- the Direct-to-Data-Plane tunnel under the default tier, or the customer-managed internal load balancer under the [Sovereign Data Plane](../architecture/sovereign-data-plane) tier -- and stored encrypted at rest in the customer's secret manager (AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, or Kubernetes Secrets). The value never enters Union.ai's control plane in any form. The Envoy router inside the customer's cluster authenticates the request against Union.ai identity. The data plane's `dataproxy` service then enforces RBAC before the value reaches the secrets backend. It asks the control plane's authorizer, which receives only the caller's identity and the requested action, never the secret value.

| Phase | Encrypted? | Details |
|-------|------------|---------|
| Client → Cloudflare edge | **Yes** | TLS 1.3 (default tier only) |
| Cloudflare edge → data plane (tunnel) | **Yes** | mTLS + Cloudflare Tunnel |
| Client → Internal load balancer | **Yes** | TLS, customer-managed certificate ([Sovereign Data Plane](../architecture/sovereign-data-plane) tier only) |
| At Envoy router (data plane) | **Plaintext in memory** | AuthN check; not persisted, cached, or logged |
| In data plane (operator) | **Plaintext in memory** | Briefly held before writing to secret backend |
| At rest (secret backend) | **Yes** | AWS Secrets Manager (AES-256/KMS), GCP Secret Manager (Google-managed or CMEK), Azure Key Vault (HSM-backed), or Kubernetes etcd encryption |

**Consumption:** When a task pod is created, the system configures it to mount the requested secrets from the backend as environment variables or files. The value is read by the data plane's secrets backend and injected into the pod. It never leaves the customer's infrastructure during this process. The control plane is not involved in secret consumption at runtime.

**Scoping:** Secrets can be scoped at the organization, domain, or project-domain level. Only task pods running within the appropriate scope can access the corresponding secrets. This ensures that teams working in different projects cannot access each other's secrets, even within the same data plane cluster.

## Verification

### Write-only API

**Reviewer focus:** Confirm that no API endpoint returns secret values and that the write-only design holds.

**How to verify:**

1. Create a test secret:

   ```bash
   flyte create secret --project myproject --domain development test-secret --value "s3cr3t-value"
   ```

2. Attempt to read it back:

   ```bash
   flyte get secret --project myproject --domain development test-secret
   ```

   The output should show name, scope, creation time, and cluster status. There should be **no value field** in the response.

3. Try every API endpoint that touches secrets. None should return the value.

4. Check the protobuf definition in the open-source Flyte repository. `GetSecretResponse` has no value field. The write-only design is enforced at the protocol level.

5. Verify the secret exists in the customer's secrets backend by checking the cloud secrets manager console directly. The value should be present there.

This verification is fully self-service and works immediately. Note that the write-only design is enforced at the protocol level: Union.ai's API structurally cannot return secret values, regardless of the caller's privilege level.

### Secret lifecycle

**Reviewer focus:** Confirm that secret values are written directly to the data plane backend through the Direct-to-Data-Plane tunnel without traversing the control plane, and are consumed entirely within the data plane at runtime.

**How to verify:**

- **Creation path:** Inspect Cloudflare Access logs for the tunnel during a secret create operation. Each request should show the authenticated Union identity, the data plane endpoint, and a 2xx status. Control plane API logs over the same window should show no payload-bearing requests for the secret.

- **Consumption path:** Inspect the task pod configuration:

  ```bash
  kubectl describe pod <task-pod> -n <workspace-namespace>
  ```

  The pod should show secrets mounted from the customer's backend (e.g., AWS Secrets Manager volume mounts or environment variable references).

- **Scoping:** Create a secret in project A, then run a task in project B that attempts to access it. The task should fail. Run the same task in project A, and it should succeed.

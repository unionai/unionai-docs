---
title: Data plane
description: The customer-owned cluster where all computation happens and all customer data rests.
icon: hdd-network
weight: 3
variants: -flyte +union
mermaid: true
---

# Data plane

The data plane runs entirely within the customer's cloud account on a Kubernetes cluster. It is where all computation occurs and where customer data is stored at rest (see [Data classification and residency](../data-protection/classification-and-residency)). In the Self-Managed model, the customer operates the data plane independently. In the Union-Managed model, Union.ai manages the Kubernetes cluster on the customer's behalf, but it still runs in the customer's cloud account.

## Components

The data plane consists of several components, each handling a specific aspect of task execution and data management.

**Envoy router** is the authentication point that fronts every customer-data request entering the cluster. Under the default tier, it sits at the egress of the Direct-to-Data-Plane tunnel; under the [Sovereign Data Plane](./sovereign-data-plane) tier, it sits behind the customer-managed internal load balancer. In either case, every request is authenticated against the requester's Union.ai identity before forwarding to the `dataproxy` service, which enforces RBAC by asking the control plane's authorizer for each decision. That check carries the caller's identity and the requested action, not customer data, so the Union.ai control plane is not on the data path.

**Dataproxy service** is the single endpoint for every customer-data request. It handles:

- **Signed URL generation** for bulk artifacts (files, directories, DataFrames, code bundles, reports) -- the `dataproxy` issues short-lived signed URLs via the tunnel so clients can read or write directly to the customer's object store. The data bytes themselves do not flow through `dataproxy`.
- **Structured I/O retrieval** -- inputs and outputs of actions (small protobuf literals) are served back through the `dataproxy`.
- **Log fetching** -- live logs from the Kubernetes API, persisted logs from the cloud log aggregator (CloudWatch, Cloud Logging, or Azure Monitor). There is no content filtering or redaction; any sensitive data (secrets, PII, stack traces) that user code writes to stdout/stderr is served unmodified.
- **Auxiliary UI proxying** -- Ray dashboards, Spark history servers, in-task debuggers, and other per-action UIs are served back through the `dataproxy` via the same authenticated path.
- **Secret writes** -- secret values from the SDK or UI are routed to the data plane secrets backend (AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, or Kubernetes Secrets) without traversing the control plane.

**Executor** is a Kubernetes controller that creates and manages the task pods based on signals from the control plane. If connectivity to the control plane is lost, in-flight pods continue running and state reconciles when the connection is restored.

**Image Builder** uses Buildkit running on the customer's Kubernetes cluster to build container images from user-submitted `Image` specifications. Source code and built images never leave the customer's infrastructure. Base images are pulled from customer-configured registries, and built images are pushed to the customer's container registry (ECR, GCR, or ACR).

**Tunnel Service** maintains the outbound-only encrypted Direct-to-Data-Plane tunnel (a Cloudflare Tunnel under the hood) from the data plane to the Cloudflare edge under the default tier. This service initiates the tunnel (no inbound ports required), performs health checks and heartbeats, and automatically reconnects if the connection drops. Under the [Sovereign Data Plane](./sovereign-data-plane) tier, the Tunnel Service is replaced by a customer-managed internal load balancer that fronts the Envoy router; the rest of the data plane components are identical.

In addition to the client-to-data-plane path, the data plane operator establishes a separate outbound gRPC connection (TLS) to the regional control plane endpoint for orchestration RPCs (cluster registration, action lifecycle, event reporting, catalog and artifact lookups, admin RPCs, RBAC authorization checks from `dataproxy`). This channel is outbound-initiated under both tiers and carries no customer data. See [Network architecture](./network) for the channel details, and [Egress requirements](./network#egress-requirements) for the specific outbound ports and endpoints.

**Metrics Reporter** ships operational metrics (resource utilization, GPU utilization, queue depth) from the data plane to the control plane on its own schedule. The push model means the control plane needs no network route into the data plane at all -- a prerequisite for the Sovereign Data Plane tier.

**Apps & Serving** provides model and application serving capabilities using Knative with a Kourier gateway. All serving infrastructure runs within the customer's cluster. Authentication is enforced on all endpoints by default (SSO for browser access, API keys for programmatic access), with an option to allow anonymous access on specific endpoints. See [Apps & Serving security](#apps--serving-security) below for details.

## Object store layout

Each data plane cluster is configured with one or more object-store buckets in the customer's cloud account, accessed via a configurable storage prefix. By default, run metadata (task inputs, including offloaded inputs, outputs, Decks and action metadata) lives under `metadata/v2/<org>/<project>/<domain>/<run-name>/<action-name>/...` within that prefix. Raw output data, such as file and DataFrame payloads and checkpoints, goes to a separate per-run raw-output prefix, which a run can redirect elsewhere. SDK-uploaded code bundles and image-build contexts have their own prefixes. This layout provides isolation: IAM policies and bucket policies can scope access to specific organizational boundaries. For the developer-facing map of what the bucket contains versus what lives in the control plane database, see [Where your data lives](../../user-guide/get-started/core-concepts/where-data-lives).

## Kubernetes security

The data plane enforces several layers of Kubernetes security to protect workloads and limit blast radius.

**Workload identity federation** means data planes on AWS, GCP, and Azure need no static cloud credentials. [Self-Managed data planes on other infrastructure](../../deployment/selfmanaged/infrastructure-recommendations/_index) can use object-storage access keys instead. See [IAM and workload identity](#iam-and-workload-identity) below for details.

**Kubernetes RBAC** restricts what each service account can do within the cluster. Platform components have scoped permissions for their specific functions, and task pods run under service accounts with minimal privileges.

**Resource limits** keep one project's workloads from claiming all of a cluster's capacity, providing both stability and a degree of isolation between projects. [Queues](../../user-guide/clusters-and-queues/resource-caps-and-scheduling) can cap the CPU, memory, and GPUs that their scheduled work requests at once. A cap counts what each action requests, not what its containers use, so a task whose limits are above its requests can use more than its share. Some Union-Managed data planes also apply a Kubernetes ResourceQuota to each project namespace. A Self-Managed data plane does so in multi-namespace mode with `clusterresourcesync.enabled: true` (see [Kubernetes RBAC](../../deployment/selfmanaged/kubernetes-rbac#choose-a-scope)).

**Network policies** aren't created by default. On a Self-Managed data plane in multi-namespace mode with `clusterresourcesync.enabled: true`, you can add a NetworkPolicy or LimitRange to every project namespace with `clusterresourcesync.additionalTemplates` (see the [Helm chart reference](../../deployment/selfmanaged/helm-chart-reference/dataplane)). A NetworkPolicy takes effect only if the cluster's network plugin enforces it.

**Pod security contexts** enforce non-root execution for platform components, reducing the impact of container escape vulnerabilities.

## Container security

When a user defines an `Image` specification, source code is uploaded to the customer's object store via presigned URL and fetched by the builder; it never transits through the control plane.

Base images are pulled from registries configured by the customer, allowing the use of hardened or pre-approved base images. Customers can apply their own image tagging conventions, vulnerability scanning policies, and registry access controls.

The SDK uploads code bundles via presigned URL, but task pods do not use presigned URLs to fetch them: they download the bundle from the customer's object store with their own workload-identity credentials (see [IAM and workload identity](#iam-and-workload-identity)).

## IAM and workload identity

On AWS, GCP, and Azure, the data plane uses two cloud identities to separate platform-level and task-level access:

**The backend identity** is used by platform services (Executor, Dataproxy). It has read/write access to the object store buckets and creates, reads, and updates secrets in the data plane's secret store. On AWS, GCP, and Azure, it is bound to platform service accounts via workload identity federation.

**The worker identity** is used by task pods (the containers running user code). It has read/write access to the object store buckets for reading inputs and writing outputs. A task receives the secrets it requests when its pod starts, and in some deployments the worker identity can also read the data plane's secret store directly. In some deployments it can also push and pull images in the data plane's container registry, which image-building tasks use.

In a Union-Managed deployment, Union.ai creates them, and their names depend on how the data plane was provisioned: ask Union.ai for the names of yours. In a Self-Managed deployment, they are the identities you create when you provision your cloud resources.

On AWS, GCP, and Azure, both identities use cloud-native workload identity federation: IRSA (IAM Roles for Service Accounts) on AWS, Workload Identity on GCP, and Azure Workload Identity on Azure. The Kubernetes service account annotations bind each pod to the appropriate IAM role automatically, and no static cloud credentials are created, stored, or rotated. [Self-Managed data planes on other infrastructure](../../deployment/selfmanaged/infrastructure-recommendations/_index) can use object-storage access keys instead, which platform services and task pods share.

## Apps & serving security

App and serving traffic flows entirely within the customer's infrastructure. No application code, data, or serving requests pass through the control plane.

Under the default tier, inbound traffic reaches the serving endpoints through Cloudflare, which provides DDoS protection, before routing to the Kourier ingress gateway running in the customer's cluster. Under the [Sovereign Data Plane](./sovereign-data-plane) tier, serving endpoints sit behind the same customer-managed internal load balancer and are reachable only from the customer's corporate network. Authentication is enforced by default on all endpoints under either tier: browser-based access uses SSO, and programmatic access uses API keys. Individual endpoints can be configured for anonymous access when required (for example, public-facing model endpoints on the default tier).

A Self-Managed data plane can also keep only its app endpoints off the public internet, without changing the rest of the data path. See [Private apps](./private-apps).

RBAC controls govern which users and service accounts can deploy applications and access specific endpoints, scoped per project. All serving infrastructure (Knative, Kourier, and the Union Operator) runs within the customer's Kubernetes cluster. In the Union-Managed model, Union.ai manages the lifecycle of this serving infrastructure (upgrades, scaling, configuration), but the infrastructure itself resides in the customer's account.

## Verification

### Components

**Reviewer focus:** Confirm that the described components are running in the customer's cluster and match the documented architecture.

**How to verify:**

1. List data plane pods and deployments:

   ```bash
   kubectl get pods -n union
   kubectl get deployments -n union -o wide
   ```

   Confirm that the Executor, Envoy router, Dataproxy, Tunnel Service (default tier only), Metrics Reporter, and other components are present.

2. Inspect a specific component:

   ```bash
   kubectl describe pod <executor-pod> -n union
   ```

   Verify the container image, service account, and resource configuration match expectations.

### Kubernetes security

**Reviewer focus:** Confirm that Kubernetes RBAC and pod security contexts are in place and correctly scoped, along with any resource quotas and network policies your data plane uses.

**How to verify:**

1. Review cluster role bindings for Union components:

   ```bash
   kubectl get clusterrolebindings | grep union
   ```

2. If you've added network policies, check them across namespaces:

   ```bash
   kubectl get networkpolicies -A
   ```

3. If your data plane uses resource quotas, verify them:

   ```bash
   kubectl get resourcequotas -A
   ```

4. Inspect pod security contexts:

   ```bash
   kubectl get pods -n <namespace> -o jsonpath='{.items[0].spec.securityContext}'
   ```

   Confirm `runAsNonRoot: true` or equivalent non-root settings on platform pods.

### Container security

**Reviewer focus:** Confirm that image builds execute entirely within the customer's infrastructure and that built images never leave the customer's registry.

**How to verify:**

1. Trigger an image build by submitting a workflow with an `Image` specification.

2. Observe the build pod:

   ```bash
   kubectl get pods -n union | grep build
   kubectl logs <buildkit-pod> -n union
   ```

   Confirm that the build pulls base images from the customer's configured registry and pushes the result to the customer's container registry.

3. Verify the image in the customer's registry:

   ```bash
   aws ecr describe-images --repository-name <repo> --image-ids imageTag=<tag>
   ```

   (Or the equivalent `gcloud` / `az` command for GCP/Azure.)

### IAM and workload identity

**Reviewer focus:** Confirm that the two identities exist with the documented permissions and, on AWS, GCP, and Azure, that workload identity federation is in use and no static credentials are present.

**How to verify:**

1. Inspect the IAM roles and their policies:

   ```bash
   aws iam get-role --role-name <backend-role>
   aws iam list-role-policies --role-name <backend-role>
   aws iam list-attached-role-policies --role-name <backend-role>

   aws iam get-role --role-name <worker-role>
   aws iam list-role-policies --role-name <worker-role>
   aws iam list-attached-role-policies --role-name <worker-role>
   ```

   Replace `<backend-role>` and `<worker-role>` with the names of your backend and worker roles. Confirm that the backend role has object store and Secrets Manager read/write access. Confirm that the worker role has object store access, plus read-only Secrets Manager access in deployments that grant it.

2. On AWS, GCP, and Azure, verify workload identity annotations on service accounts:

   ```bash
   kubectl get sa -n union -o yaml | grep role-arn
   ```

   Each service account should have an annotation binding it to the appropriate IAM role via IRSA (or the equivalent for GCP/Azure).

3. On AWS, confirm no static credentials exist:

   ```bash
   kubectl get secrets -n union -o name | grep -i aws
   ```

   There should be no secrets containing static AWS access keys. Workload identity federation eliminates the need for them.

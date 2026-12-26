---
title: Authorization
weight: 4
variants: -flyte +union
mermaid: true
---
# Authorization

{{< key product_name >}} Self-Hosted deployments support configurable authorization backends to control who can perform which actions on platform resources. The authorization mode determines how access control decisions are made for API requests from the console, CLI, and SDK.

Unlike other deployment models where {{< key product_name >}} manages RBAC for you, **Self-Hosted deployments let you choose the authorization model** that fits your organization's security requirements.

## Prerequisites

Authorization builds on top of [authentication]({{< relref "authentication" >}}). Before configuring authorization, ensure:

1. **Authentication is configured and working** — all five OAuth2 applications are created and the control plane is accepting authenticated requests.
2. **Custom claims are configured on your authorization server.** See the authentication guide for the authoritative configuration of each claim:

| Claim | Required for | Configuration reference |
|-------|--------------|-------------------------|
| `sub` | All modes — primary identity for authorization decisions | [Subject claim requirements]({{< relref "authentication#subject-claim-requirements" >}}) (covers `subjectClaimNames` fallback chain) |
| `identitytype` | Union mode — distinguishes users from service accounts. Not strictly required for External mode. | [Identity type claim requirements]({{< relref "authentication#identity-type-claim-requirements" >}}) |
| `preferred_username` | All modes — identity injection ("Owned By" display) | [Authorization server setup]({{< relref "authentication#authorization-server-setup" >}}) |

3. **You understand which OAuth apps generate which identity types:**

| OAuth App | # | Token `sub` claim | Identity type | Purpose in authorization |
|-----------|---|-------------------|---------------|--------------------------|
| Browser login | 1 | User's internal ID | `user` | End-user console/UI actions |
| CLI | 2 | User's internal ID (interactive) or app's client ID (service credentials) | `user` or `app` | End-user or automated CLI actions |
| Service-to-service | 3 | App's client ID | `app` | Internal platform calls |
| Operator | 4 | App's client ID | `app` | Dataplane → controlplane operations |
| EAGER | 5 | App's client ID | `app` | Task pod operations on behalf of users |

> [!NOTE]
> Apps 3–5 are internal platform service accounts. Your external authorization server must grant them appropriate permissions for the platform to function. See [Service account permissions](#service-account-permissions) below.

## Architecture

All controlplane services route authorization decisions through a centralized authorization component that delegates to the configured backend:

```mermaid
graph LR
    subgraph cp["Controlplane"]
        A["Service A"] --> Auth["Authorize()"]
        B["Service B"] --> Auth
        C["Service C"] --> Auth
        D["Service ..."] --> Auth
        Auth --> Backend["Backend\n(Noop / Union / External)"]
    end
```

Each controlplane service forwards `Authorize()` calls and the configured backend returns allow/deny decisions.

## Authorization modes

{{< key product_name >}} supports three authorization modes:

| Mode | Backend | Best for | Enforcement | Configuration |
|------|---------|----------|-------------|---------------|
| **Noop** | None | Isolated or high-trust environments | All requests allowed | Default, no config needed |
| **Union** | {{< key product_name >}} RBAC | Out-of-the-box RBAC, fully integrated with the {{< key product_name >}} console | {{< key product_name >}}-managed policies | Built-in, enable via config |
| **External** | BYO gRPC server | Organizations with existing RBAC/policy systems | Your own policies | Requires external server |

### Noop (default)

No authorization enforcement — all authenticated requests are allowed. This is the default mode.

**When to use:**
- Development and testing environments
- Small teams where all users are trusted
- Initial deployment before configuring authorization
- Environments where authentication alone provides sufficient access control

**Trade-offs:**
- No access control beyond authentication
- Any authenticated user can perform any action on any resource
- No audit trail of authorization decisions

### Union (built-in RBAC) — recommended

{{< key product_name >}}'s built-in authorization engine, **embedded in the controlplane Helm chart**. It deploys automatically when enabled, with no separate chart installation required. Provides role-based access control with predefined roles (Admin, Contributor, Viewer) and policy-based fine-grained permissions.

> [!NOTE]
> The Helm config accepts both `type: "Union"` (preferred) and `type: "UserClouds"` (legacy name). Both activate the same built-in authorization engine. Use `"Union"` for new deployments.

**When to use:**
- Production deployments wanting out-of-the-box RBAC with no additional infrastructure
- Organizations that need role management through the {{< key product_name >}} console
- Teams wanting a performant, battle-tested authorization backend with low operational burden

> [!WARNING]
> **Union mode requires identity type claim resolution.** If your IdP cannot emit a claim that distinguishes users from applications, use **External** authorization mode instead. See [Identity type claim requirements]({{< relref "authentication#identity-type-claim-requirements" >}}) for IdP configuration and the `USE_EXTERNAL_IDENTITY` fallback.

**Trade-offs:**
- Built-in role management (Admin, Contributor, Viewer) with full RBAC — assign users and groups to roles with resource-level granularity
- Zero additional infrastructure — embedded in the controlplane chart, managed by {{< key product_name >}}
- Uses the controlplane database for policy storage — no separate database required
- This is the same authorization engine used by {{< key product_name >}}'s managed deployments

#### Enabling Union mode

Set the authorizer type in your controlplane Helm values:

```yaml
services:
  authorizer:
    configMap:
      authorizer:
        type: "Union"    # or "UserClouds" (legacy name, same engine)
```

No additional infrastructure is needed — the authorization engine is embedded in the controlplane chart and deploys automatically.

#### Bootstrap configuration

When Union mode starts for the first time, it bootstraps the authorization database with:
- An **organization** (your deployment's org ID)
- **Domains** (development, staging, production)
- **Projects** to pre-create (optional)
- **Service accounts** with their roles
- **Admin users** (name + subject) who can manage RBAC via the console

Configure bootstrap in your Helm values:

```yaml
services:
  authorizer:
    configMap:
      authorizer:
        type: "Union"
        bootstrap:
          organization: "{{ .Values.global.UNION_ORG }}"
          domains:
            - development
            - staging
            - production
          projects:
            - "<project-name>"               # Projects to bootstrap (e.g. "union-health-monitoring")
          serviceAccounts:
            - clientId: "<service-to-service-subject>"   # App 3 — sub claim value
              name: "service-to-service"
              role: "Admin"
            - clientId: "<operator-subject>"              # App 4 — sub claim value
              name: "operator"
              role: "Admin"
            - clientId: "<eager-subject>"                 # App 5 — sub claim value
              name: "eager"
              role: "Admin"
          adminUsers:
            - name: "<admin-email>"
              subject: "<admin-sub-claim>"   # The user's sub claim value from your IdP
```

> [!WARNING]
> The `clientId` field in `serviceAccounts` must match the **resolved `sub` claim value** from your IdP's client_credentials tokens — not necessarily the OAuth Client ID. See [Subject claim requirements]({{< relref "authentication#subject-claim-requirements" >}}) for provider-specific values and the `subjectClaimNames` fallback chain.

> [!NOTE]
> **All three service accounts (Apps 3, 4, 5) must be bootstrapped with Admin role.** Without this, internal platform operations will fail:
> - **App 3** (service-to-service): Internal controlplane service communication
> - **App 4** (operator): Dataplane registration, heartbeats, cluster management
> - **App 5** (EAGER): Task pod execution, workflow registration

#### Trusted identity claims

The controlplane must know which callers are trusted internal services. This is configured via `trustedIdentityClaims` in the Helm values:

```yaml
configMap:
  union:
    connection:
      trustedIdentityClaims:
        enabled: true
        externalIdentityClaim: ""           # The subject value of the internal S2S client
        externalIdentityTypeClaim: "app"    # Identity type for internal services
```

The `externalIdentityClaim` is typically set via the `INTERNAL_SUBJECT_ID` global (defaults to `INTERNAL_CLIENT_ID`). This tells the controlplane: "tokens with this `sub` claim are from our internal S2S service and should be trusted for inter-service communication."

#### Recommended migration path

1. **Start with Noop** — deploy with `type: "Noop"` to verify authentication works end-to-end without authorization enforcement
2. **Verify all five OAuth apps** — ensure browser login, CLI, and service-to-service authentication all work
3. **Configure bootstrap** — set `serviceAccounts` with the correct subject values for your IdP, and `adminUsers` with your initial admin
4. **Switch to Union** — change `type: "Union"` and redeploy. The authorizer will bootstrap on first start
5. **Assign roles** — use the {{< key product_name >}} console to assign roles to additional users

> [!NOTE]
> If you switch from Noop to Union and internal services start failing with permission errors, check the authorizer logs for denied subjects. The most common causes are:
> 1. `clientId` in `serviceAccounts` not matching the actual `sub` claim value from your IdP.
> 2. Worker application tokens omitting an `identitytype` claim, causing them to be normalized to `user` (viewer role) instead of `app` (admin role). Map worker Client IDs in `identityTypeClaimsForApps.client_id` (see [Authentication]({{< relref "authentication#identity-type-claim-requirements" >}})).

### External

Delegates authorization decisions to a BYO (bring-your-own) gRPC server. The external server receives the caller's identity, the requested action, and the target resource, and returns an allow/deny decision.

> [!WARNING]
> The external authorization server is called on **every API request**. Its latency directly impacts platform response times. Ensure your server can handle the request volume with low latency (<10ms p99 recommended).

**When to use:**
- Organizations with existing RBAC/policy engines (e.g. OPA, Cedar, custom systems) where a sync with {{< key product_name >}}'s native authorization is undesirable or not possible
- Enterprises requiring authorization integration with internal identity management
- Deployments needing custom authorization logic beyond role-based access

**Trade-offs:**
- Full control over authorization policies and logic
- Requires building, deploying, and operating an external authorization server
- The external server is on the critical path — its reliability and performance directly impact platform availability
- Higher operational burden than Union mode — you own the server's uptime, scaling, and policy management
- {{< key product_name >}} owns the authorization routing layer; you own the external backend

> [!NOTE]
> A **fail-open** option (`failOpen: true`) allows requests when the external server is unreachable. This trades security for availability — use with caution in production.

## Configuration

Authorization mode is set in the controlplane Helm values under `services.authorizer.configMap.authorizer`. The key configuration fields are:

- **`type`** — `"Noop"` (default), `"Union"` or `"UserClouds"` (built-in RBAC), or `"External"` (BYO server)
- **`bootstrap`** — initial service accounts, admin users, and organization (Union mode only)
- **`externalClient.grpcConfig.host`** — gRPC target for your external server (External mode only). Uses standard gRPC name resolution (`dns:///`, `unix:///`, etc.)
- **`externalClient.grpcConfig.insecure`** — `true` for plaintext, `false` for TLS
- **`externalClient.failOpen`** — `true` to allow requests when the external server is unreachable (default: `false`)

See [Enabling Union mode](#enabling-union-mode) or [External authorization server contract](#external-authorization-server-contract) below for mode-specific configuration.

## External authorization server contract

This section applies only to **External** mode and defines what your authorization server must implement.

### gRPC contract

Your server must implement the `AuthorizerService.Authorize` unary RPC:

```protobuf
service AuthorizerService {
  rpc Authorize(AuthorizeRequest) returns (AuthorizeResponse);
}
```

**Request fields:**

| Field | Type | Description |
|-------|------|-------------|
| `identity` | `Identity` | The caller's identity — contains the subject string (see [Identity resolution](#identity-resolution)) |
| `action` | `Action` enum | The operation being requested |
| `resource` | `Resource` | The target resource (organization, domain, project, or cluster) |
| `organization` | `string` | The organization identifier |

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `allowed` | `bool` | `true` to allow the request, `false` to deny |

### Identity resolution

The caller's identity arrives through two channels:

#### Subject (`AuthorizeRequest.identity`)

The `identity` field contains the caller's subject (the JWT `sub` claim). The proto type depends on your identity provider's configuration:

| Scenario | Proto type | When |
|----------|-----------|------|
| IdP without `identitytype` custom claim | `external_identity` | Default for selfhosted with non-Okta IdPs (Apple IdMS, Entra ID, etc.) |
| IdP with `identitytype: "user"` | `user_id` | When Okta or equivalent (such as PingOne attribute mapping) configures the custom claim |
| IdP with `identitytype: "app"` | `application_id` | OAuth app credentials with the custom claim |

> [!NOTE]
> The `identitytype` custom claim is **not required** for External authorization. Most selfhosted deployments will see `external_identity` for all callers. Your server should extract the subject from whichever proto type arrives and use it to look up the caller's role — do not rely on the proto type to distinguish users from apps. Instead, match the subject against known service account client IDs (see [Service account permissions](#service-account-permissions)).

> [!NOTE]
> Runs started by a trigger act as a *workload* identity. {{< key product_name >}} decides those calls itself with a fixed built-in policy (the run's own project and domain only), so they never reach your server.

#### Token (gRPC metadata)

The raw JWT/OIDC token is forwarded in the `authorization` gRPC metadata header (as `Bearer <token>`). Your server can decode the JWT payload to read claims (`sub`, `email`, `groups`, etc.) without signature verification — the token has already been validated upstream by the platform.

**Token availability by request path:**

| Request path | Token available | Notes |
|-------------|----------------|-------|
| SDK/CLI (PKCE) | Yes | User's access token in `authorization` header |
| Browser (cookie-based) | Yes | Extracted from session cookie, normalized to `authorization` header |
| Service-to-service (Apps 3, 4, 5) | Yes | Client credentials token |
| Internal background workers | No | Background tasks operate with identity headers only |

> [!WARNING]
> **Not every request carries a token.** Internal platform background processes (e.g., execution claim workers) make authorization calls with a subject in the proto identity but no token in gRPC metadata. Your server must handle requests where the subject is present but no `authorization` header exists. See [Service account permissions](#service-account-permissions) for the specific subjects and permissions required.

### Actions

Each `Authorize` call carries one action from the `Action` enum. Values 1–4 are deprecated, 18 is reserved for {{< key product_name >}}'s internal tenant management, and 37 is reserved. The last column shows which {{< key product_name >}} built-in roles hold each action in Union mode, as a starting point for mapping your own roles.

| Action | Value | Description | Union built-in roles |
|--------|-------|-------------|----------------------|
| `ACTION_VIEW_FLYTE_INVENTORY` | 5 | Read Flyte workflows, tasks and launch plans | Admin, Contributor, Viewer |
| `ACTION_VIEW_FLYTE_EXECUTIONS` | 6 | View Flyte executions | Admin, Contributor, Viewer |
| `ACTION_REGISTER_FLYTE_INVENTORY` | 7 | Register new versions of Flyte workflows, tasks and launch plans | Admin, Contributor |
| `ACTION_CREATE_FLYTE_EXECUTIONS` | 8 | Create new Flyte workflow and task executions | Admin, Contributor |
| `ACTION_ADMINISTER_PROJECT` | 9 | Create new projects and update project descriptions | Admin |
| `ACTION_MANAGE_PERMISSIONS` | 10 | Add users, roles and update role assignments | Admin |
| `ACTION_ADMINISTER_ACCOUNT` | 11 | Manage account-wide settings | Admin |
| `ACTION_MANAGE_CLUSTER` | 12 | Operations for clusters | Admin |
| `ACTION_EDIT_EXECUTION_RELATED_ATTRIBUTES` | 13 | Edit execution related attributes, including TASK_RESOURCE, WORKFLOW_EXECUTION_CONFIG, and EXTERNAL_RESOURCE | Admin, Contributor |
| `ACTION_EDIT_CLUSTER_RELATED_ATTRIBUTES` | 14 | Edit cluster related attributes, including CLUSTER_RESOURCE and CLUSTER_ASSIGNMENT | Admin, Contributor |
| `ACTION_EDIT_UNUSED_ATTRIBUTES` | 15 | Edit unused attributes, including EXECUTION_QUEUE, EXECUTION_CLUSTER_LABEL, QUALITY_OF_SERVICE_SPECIFICATION, and PLUGIN_OVERRIDE | Admin |
| `ACTION_SUPPORT_SYSTEM_LOGS` | 16 | View system logs | Admin |
| `ACTION_VIEW_IDENTITIES` | 17 | View identities | Admin, Contributor, Viewer |
| `ACTION_MANAGE_QUEUE` | 19 | Manage cluster queues | Admin |
| `ACTION_VIEW_CLUSTER_CONFIG` | 20 | View the component configuration of a cluster | Admin |
| `ACTION_VIEW_LLM_GATEWAY` | 21 | View the org's LLM gateway, its providers, virtual keys, and usage | Admin, Contributor, Viewer |
| `ACTION_MANAGE_LLM_GATEWAY` | 22 | Deploy/delete the org's LLM gateway and manage its upstream providers | Admin |
| `ACTION_MANAGE_LLM_GATEWAY_KEYS` | 23 | Issue and revoke LLM gateway virtual keys | Admin, Contributor |
| `ACTION_VIEW_SECRETS` | 24 | Read secrets (get, list) | Admin, Contributor |
| `ACTION_MANAGE_SECRETS` | 25 | Create, update and delete secrets | Admin, Contributor |
| `ACTION_MANAGE_APPS` | 26 | Deploy, update and delete apps | Admin, Contributor |
| `ACTION_MANAGE_TRIGGERS` | 27 | Activate and deactivate existing triggers | Admin, Contributor |
| `ACTION_EDIT_SETTINGS` | 28 | Create and update settings | Admin |
| `ACTION_MANAGE_API_KEYS` | 29 | Create and delete API keys | Admin, Contributor |
| `ACTION_VIEW_APPS` | 30 | Read apps (get, list, watch, logs, replicas) | Admin, Contributor, Viewer |
| `ACTION_VIEW_TRIGGERS` | 31 | Read triggers (get, list, revision history) | Admin, Contributor, Viewer |
| `ACTION_VIEW_WORKSPACES` | 32 | Read workspace definitions and instances | Admin, Contributor, Viewer |
| `ACTION_MANAGE_WORKSPACES` | 33 | Create and update workspace definitions; start and stop workspace instances | Admin, Contributor |
| `ACTION_VIEW_ARTIFACTS` | 34 | Read artifacts (get, search, list, cards, usage) | Admin, Contributor, Viewer |
| `ACTION_MANAGE_ARTIFACTS` | 35 | Create, declare, tag and delete artifacts; register producers and consumers | Admin, Contributor |
| `ACTION_VIEW_SETTINGS` | 36 | Read settings | Admin, Contributor, Viewer |
| `ACTION_VIEW_CLUSTERS` | 38 | Read clusters, cluster pools and node groups | Admin, Contributor, Viewer |
| `ACTION_VIEW_PERMISSIONS` | 39 | Read roles, policies and their assignments | Admin |
| `ACTION_VIEW_USAGE` | 40 | Read usage, metrics, quotas and credits | Admin, Contributor, Viewer |
| `ACTION_VIEW_BILLING` | 41 | Read the org's billing: plan, payment method, unpaid invoices and invoice history | Admin |
| `ACTION_MANAGE_BILLING` | 42 | Change how the org pays: save a card, open the billing portal | Admin |

> [!WARNING]
> The enum grows across releases, and operations on secrets, apps, triggers, workspaces, artifacts, settings, API keys, clusters, permissions and usage each have their own action rather than the `VIEW_FLYTE_*`, `CREATE_FLYTE_EXECUTIONS` and `REGISTER_FLYTE_INVENTORY` actions. Deny actions your server does not recognize, regenerate your stubs when you upgrade, and review this table and the [service account permissions](#service-account-permissions) before each upgrade. To update a server whose roles grant coarse actions, see [Mapping coarse actions to granular actions](#mapping-coarse-actions-to-granular-actions).

### Mapping coarse actions to granular actions

If your server grants roles the coarse actions (`VIEW_FLYTE_*`, `CREATE_FLYTE_EXECUTIONS`, `REGISTER_FLYTE_INVENTORY`, `ADMINISTER_*`, `MANAGE_PERMISSIONS`), it denies the operations that now check a granular action. For example, reading settings checks `ACTION_VIEW_SETTINGS` rather than `ACTION_VIEW_FLYTE_INVENTORY`.

To keep each role's access unchanged, grant every role that holds a coarse action the granular actions in its row:

| Coarse action | Granular actions |
|---------------|------------------|
| `CREATE_FLYTE_EXECUTIONS` | `VIEW_SECRETS`, `MANAGE_SECRETS`, `MANAGE_APPS`, `MANAGE_WORKSPACES`, `MANAGE_ARTIFACTS`, `MANAGE_API_KEYS` |
| `REGISTER_FLYTE_INVENTORY` | `MANAGE_TRIGGERS`, `MANAGE_WORKSPACES`, `MANAGE_ARTIFACTS` |
| `ADMINISTER_PROJECT` | `EDIT_SETTINGS` |
| `VIEW_FLYTE_EXECUTIONS` | `VIEW_APPS`, `VIEW_WORKSPACES`, `VIEW_CLUSTERS`, `VIEW_USAGE`, `VIEW_IDENTITIES` |
| `VIEW_FLYTE_INVENTORY` | `VIEW_TRIGGERS`, `VIEW_WORKSPACES`, `VIEW_ARTIFACTS`, `VIEW_SETTINGS`, `VIEW_CLUSTERS`, `VIEW_USAGE` |
| `MANAGE_PERMISSIONS` | `VIEW_PERMISSIONS` |
| `ADMINISTER_ACCOUNT` | `VIEW_BILLING`, `MANAGE_BILLING` |

This matches how the Union built-in roles hold these actions. A role that can only view does not get `MANAGE_API_KEYS`, and writing a project's settings needs `ADMINISTER_PROJECT`, so `EDIT_SETTINGS` follows it.

In Python, with each role's actions as a set of enum values:

```python
for actions in role_permissions.values():
    actions |= {granular for coarse, granular in ACTION_SPLITS if coarse in actions}
```

where `ACTION_SPLITS` is the table above as a list of `(coarse, granular)` pairs.

### Service account permissions

Your external authorization server **must** grant appropriate permissions to the internal platform service accounts (OAuth Apps 3–5 from [Authentication]({{< relref "authentication" >}})). **Without these, internal platform operations will fail.**

| OAuth App | # | Subject (`sub` claim) | Required permissions |
|-----------|---|----------------------|----------------------|
| Service-to-service | 3 | `INTERNAL_CLIENT_ID` value | Every action except `MANAGE_TENANT`, `VIEW_CLUSTER_CONFIG`, the LLM gateway actions (21–23) and `MANAGE_API_KEYS` |
| Operator | 4 | `AUTH_CLIENT_ID` value | `VIEW_FLYTE_INVENTORY`, `VIEW_FLYTE_EXECUTIONS`, `CREATE_FLYTE_EXECUTIONS`, `MANAGE_CLUSTER`, `VIEW_IDENTITIES`, `MANAGE_QUEUE`, `VIEW_SECRETS`, `MANAGE_SECRETS`, `MANAGE_APPS`, `VIEW_APPS`, `VIEW_TRIGGERS`, `VIEW_WORKSPACES`, `MANAGE_WORKSPACES`, `VIEW_ARTIFACTS`, `MANAGE_ARTIFACTS`, `VIEW_SETTINGS`, `VIEW_CLUSTERS`, `VIEW_USAGE` |
| EAGER | 5 | EAGER app client ID | `VIEW_FLYTE_INVENTORY`, `VIEW_FLYTE_EXECUTIONS`, `REGISTER_FLYTE_INVENTORY`, `CREATE_FLYTE_EXECUTIONS`, `EDIT_EXECUTION_RELATED_ATTRIBUTES`, `EDIT_CLUSTER_RELATED_ATTRIBUTES`, `VIEW_IDENTITIES`, `VIEW_SECRETS`, `MANAGE_SECRETS`, `MANAGE_APPS`, `MANAGE_TRIGGERS`, `EDIT_SETTINGS`, `VIEW_APPS`, `VIEW_TRIGGERS`, `VIEW_WORKSPACES`, `MANAGE_WORKSPACES`, `VIEW_ARTIFACTS`, `MANAGE_ARTIFACTS`, `VIEW_SETTINGS`, `VIEW_CLUSTERS`, `VIEW_USAGE` |

These sets cover every operation each account can perform and may be broader than your deployment needs. To narrow them, run your server in allow-and-log mode first and record which actions each account requests.

> [!NOTE]
> The image builder reads task definitions from the `production` domain of the `system` project. Allow `ACTION_VIEW_FLYTE_INVENTORY` on that project and domain for every authenticated subject, as {{< key product_name >}}'s example server does, or image builds can fail for users your policy doesn't otherwise grant it.

> [!WARNING]
> If the operator service account (App 4) is not granted `MANAGE_CLUSTER`, the dataplane will be unable to register with the controlplane or send heartbeats. If the EAGER service account (App 5) is not granted execution permissions, task pods will fail to launch child tasks or register workflow artifacts.

### Configuring service accounts

The three internal OAuth apps must be registered in your external server's permission mapping. Their `sub` claims identify the calling application — use the values configured during [authentication setup]({{< relref "authentication" >}}).

> [!NOTE]
> **Provider-specific subject values:** See [Subject claim requirements]({{< relref "authentication#subject-claim-requirements" >}}) for how `sub` resolves per IdP and how to configure the `subjectClaimNames` fallback chain.

To find the client IDs for your deployment, check the controlplane Helm values:

| OAuth App | # | Helm global variable | Required permissions |
|-----------|---|---------------------|----------------------|
| Service-to-service | 3 | `INTERNAL_CLIENT_ID` | See [Service account permissions](#service-account-permissions) |
| Operator | 4 | `AUTH_CLIENT_ID` | See [Service account permissions](#service-account-permissions) |
| EAGER | 5 | (EAGER app client ID) | See [Service account permissions](#service-account-permissions) |

> [!WARNING]
> The platform does **not** bypass external authorization for its own service accounts. Your server must explicitly grant them the required permissions. If the operator (App 4) is denied `MANAGE_CLUSTER`, the dataplane cannot register or heartbeat. If EAGER (App 5) is denied execution permissions, task pods cannot launch child tasks.

### Reference implementation

The following is a complete Python example of an external authorization server. It uses a static YAML config to map subjects to roles, and roles to permitted actions.

**config.yaml** — subject-to-role mapping:

```yaml
port: 50051

# Internal platform service accounts — REQUIRED.
# Use the OAuth app client IDs from your identity provider (the same
# values configured during authentication setup). The server grants
# each the minimum permissions needed for the platform to function.
service_accounts:
  internal: "<INTERNAL_CLIENT_ID>"   # App 3: service-to-service (all actions)
  operator: "<AUTH_CLIENT_ID>"       # App 4: dataplane operator (cluster mgmt)
  eager: "<EAGER_CLIENT_ID>"         # App 5: task execution (register + launch)
```

**server.py** — identity extraction and service account authorization:

```python
#!/usr/bin/env python3
"""External authorization server for Union selfhosted deployments.

Demonstrates how to:
1. Extract identity and token from the Authorize() request
2. Grant required permissions to internal platform service accounts
3. Delegate human user authorization to your own logic
"""

import argparse
import base64
import json
import logging
import sys
from concurrent import futures

import grpc
import yaml

sys.path.insert(0, "gen")
from authorizer import authorizer_pb2_grpc, payload_pb2  # noqa: E402
from common import authorization_pb2  # noqa: E402

log = logging.getLogger("authz")

# Action enum → name for logging
ACTION_NAMES = {
    v.number: v.name
    for v in authorization_pb2.Action.DESCRIPTOR.values
    if v.number >= 5
}

# Minimum permissions each internal service account needs.
# These are non-negotiable — without them the platform breaks.
def _actions(*names: str) -> set[int]:
    return {authorization_pb2.Action.Value(f"ACTION_{n}") for n in names}


INTERNAL_SERVICE_ACCOUNT_PERMISSIONS = {
    # App 3 (INTERNAL_CLIENT_ID): the platform's own identity.
    "internal": set(ACTION_NAMES.keys()) - _actions(
        "MANAGE_TENANT", "VIEW_CLUSTER_CONFIG", "VIEW_LLM_GATEWAY",
        "MANAGE_LLM_GATEWAY", "MANAGE_LLM_GATEWAY_KEYS", "MANAGE_API_KEYS",
    ),
    # App 4 (AUTH_CLIENT_ID): dataplane operator.
    "operator": _actions(
        "VIEW_FLYTE_INVENTORY",
        "VIEW_FLYTE_EXECUTIONS",
        "CREATE_FLYTE_EXECUTIONS",
        "MANAGE_CLUSTER",
        "VIEW_IDENTITIES",
        "MANAGE_QUEUE",
        "VIEW_SECRETS",
        "MANAGE_SECRETS",
        "MANAGE_APPS",
        "VIEW_APPS",
        "VIEW_TRIGGERS",
        "VIEW_WORKSPACES",
        "MANAGE_WORKSPACES",
        "VIEW_ARTIFACTS",
        "MANAGE_ARTIFACTS",
        "VIEW_SETTINGS",
        "VIEW_CLUSTERS",
        "VIEW_USAGE",
    ),
    # App 5 (EAGER client ID): task execution runtime.
    "eager": _actions(
        "VIEW_FLYTE_INVENTORY",
        "VIEW_FLYTE_EXECUTIONS",
        "REGISTER_FLYTE_INVENTORY",
        "CREATE_FLYTE_EXECUTIONS",
        "EDIT_EXECUTION_RELATED_ATTRIBUTES",
        "EDIT_CLUSTER_RELATED_ATTRIBUTES",
        "VIEW_IDENTITIES",
        "VIEW_SECRETS",
        "MANAGE_SECRETS",
        "MANAGE_APPS",
        "MANAGE_TRIGGERS",
        "EDIT_SETTINGS",
        "VIEW_APPS",
        "VIEW_TRIGGERS",
        "VIEW_WORKSPACES",
        "MANAGE_WORKSPACES",
        "VIEW_ARTIFACTS",
        "MANAGE_ARTIFACTS",
        "VIEW_SETTINGS",
        "VIEW_CLUSTERS",
        "VIEW_USAGE",
    ),
}


def decode_jwt_payload(token: str) -> dict | None:
    """Base64-decode the JWT payload (no signature verification needed —
    the token is pre-validated by the platform)."""
    parts = token.split(".")
    if len(parts) != 3:
        return None
    payload = parts[1] + "=" * ((-len(parts[1])) % 4)
    return json.loads(base64.urlsafe_b64decode(payload))


class AuthorizerServicer(authorizer_pb2_grpc.AuthorizerServiceServicer):

    def __init__(self, config: dict):
        # Map internal service account client IDs → their permission sets.
        # These come from config.yaml and match the OAuth app client IDs
        # configured during authentication setup.
        self.service_accounts: dict[str, set[int]] = {}
        for key, client_id in config.get("service_accounts", {}).items():
            perms = INTERNAL_SERVICE_ACCOUNT_PERMISSIONS.get(key)
            if perms and client_id:
                self.service_accounts[client_id] = perms

    def Authorize(self, request, context):
        # --- 1. Extract subject from the proto identity ---
        # The proto type varies by IdP configuration:
        #   - external_identity: IdP without identitytype claim (most selfhosted)
        #   - user_id: IdP with identitytype="user"
        #   - application_id: IdP with identitytype="app"
        # Extract the subject from whichever type arrives.
        identity = request.identity
        subject = ""
        if identity.HasField("external_identity"):
            subject = identity.external_identity.subject
        elif identity.HasField("user_id"):
            subject = identity.user_id.subject
        elif identity.HasField("application_id"):
            subject = identity.application_id.subject

        # --- 2. Extract token from gRPC metadata ---
        # The JWT is forwarded in the "authorization" metadata header.
        # Not every request carries a token — internal background workers
        # may call Authorize() without one.
        metadata = dict(context.invocation_metadata())
        auth_header = metadata.get("authorization", "")
        token = auth_header[7:] if auth_header.lower().startswith("bearer ") else ""

        # --- 3. Decode JWT claims (if token available) ---
        # The token is pre-validated upstream — no signature verification
        # needed. Decode to read claims: sub, email, groups, etc.
        claims = decode_jwt_payload(token) if token else None

        # --- 4. Extract the action and resource ---
        action = request.action
        action_name = ACTION_NAMES.get(action, str(action))
        organization = request.organization

        # Resource is a oneof: project, domain, organization, or cluster
        resource = request.resource
        resource_desc = ""
        if resource.HasField("project"):
            p = resource.project
            domain = p.domain.name if p.HasField("domain") else "?"
            resource_desc = f"{organization}/{domain}/{p.name}"
        elif resource.HasField("domain"):
            resource_desc = f"{organization}/{resource.domain.name}"
        elif resource.HasField("cluster"):
            resource_desc = f"{organization}/{resource.cluster.name}"
        else:
            resource_desc = organization

        # --- 5. Authorize internal service accounts ---
        # The platform does NOT bypass external authorization for its own
        # service accounts. Your server MUST grant them the required
        # permissions or the platform will stop functioning.
        if subject in self.service_accounts:
            allowed = action in self.service_accounts[subject]
            log.info(
                "%s sub=%s (service-account) action=%s resource=%s",
                "ALLOWED" if allowed else "DENIED", subject, action_name, resource_desc,
            )
            return payload_pb2.AuthorizeResponse(allowed=allowed)

        # --- 6. Authorize human users ---
        # Replace this with your own authorization logic (OPA, Cedar,
        # internal RBAC, policy engine, token exchange, etc.)
        # Available data:
        #   - subject: the user's identity (from 'sub' claim)
        #   - claims: decoded JWT with sub, email, groups, identitytype, etc.
        #   - token: raw JWT for downstream use (may be empty for background workers)
        #   - action: the Action enum value being requested
        #   - resource: the target resource (project, domain, cluster, org)
        log.info("subject=%s action=%s resource=%s", subject, action_name, resource_desc)
        if claims:
            log.info(
                "  JWT: sub=%s type=%s iss=%s exp=%s",
                claims.get("sub"), claims.get("identitytype"),
                claims.get("iss"), claims.get("exp"),
            )

        allowed = True  # TODO: implement your authorization logic
        return payload_pb2.AuthorizeResponse(allowed=allowed)


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
    parser = argparse.ArgumentParser()
    parser.add_argument("--config", default="config.yaml")
    args = parser.parse_args()
    with open(args.config) as f:
        config = yaml.safe_load(f)

    server = grpc.server(futures.ThreadPoolExecutor(max_workers=4))
    authorizer_pb2_grpc.add_AuthorizerServiceServicer_to_server(
        AuthorizerServicer(config), server
    )
    port = config.get("port", 50051)
    server.add_insecure_port(f"[::]:{port}")
    server.start()
    log.info("External AuthZ server listening on port %d", port)
    server.wait_for_termination()
```

The server above allows every human user and logs each call, which makes it a useful first step: run it, exercise the platform, and confirm how your users, OAuth apps and the platform service accounts appear before you add real policy.

### Generating server stubs

The contract is defined by 14 `.proto` files: Union's authorizer protos plus the `flyteidl2/common` protos they import. {{< key product_name >}} support provides them as a bundle. Keep the package names unchanged: {{< key product_name >}} calls `/cloudidl.authorizer.AuthorizerService/Authorize`, and gRPC routes on that full name.

```
authorizer/authorizer.proto   common/authorization.proto   flyteidl2/common/authorization.proto
authorizer/definition.proto   common/deployment.proto      flyteidl2/common/identifier.proto
authorizer/payload.proto      common/identifier.proto      flyteidl2/common/identity.proto
                              common/identity.proto        flyteidl2/common/policy.proto
                              common/policy.proto          flyteidl2/common/role.proto
                              common/role.proto
```

Put a `buf.yaml` at the root of the bundle and resolve its dependencies:

```yaml
version: v2
deps:
  - buf.build/bufbuild/protovalidate:v0.14.1
  - buf.build/googleapis/googleapis
```

```shell
buf dep update
```

Then add a `buf.gen.yaml` for your language and run `buf generate`. For Python:

```yaml
version: v2
plugins:
  - remote: buf.build/protocolbuffers/python
    out: gen
  - remote: buf.build/protocolbuffers/pyi
    out: gen
  - remote: buf.build/grpc/python
    out: gen
```

For Go, use managed mode to place the generated packages under your own module path:

```yaml
version: v2
managed:
  enabled: true
  override:
    - file_option: go_package_prefix
      value: example.com/yourorg/authz/gen
  disable:
    - module: buf.build/bufbuild/protovalidate
    - module: buf.build/googleapis/googleapis
plugins:
  - remote: buf.build/protocolbuffers/go
    out: gen
    opt: paths=source_relative
  - remote: buf.build/grpc/go
    out: gen
    opt: paths=source_relative
```

```shell
buf generate
pip install grpcio protobuf pyyaml --extra-index-url https://buf.build/gen/python bufbuild-protovalidate-protocolbuffers-python
python server.py --config config.yaml
```

Generated code imports `buf/validate/validate.proto`. For Python, install `bufbuild-protovalidate-protocolbuffers-python` as shown; Go resolves it through `buf.build/gen/go/bufbuild/protovalidate`.

> [!NOTE]
> This reference implementation is intended for testing and development. Production implementations should integrate with your organization's identity and policy management systems.

## Observability

The controlplane exposes Prometheus metrics for monitoring authorization decisions and backend health. These are included in the controlplane Grafana dashboard under the **Authorizer** row.

### Key metrics

| Metric | Type | Description |
|--------|------|-------------|
| `authz_allowed{action}` | Counter | Allowed decisions by action type |
| `authz_denied{action}` | Counter | Denied decisions by action type |
| `authorize_duration` | Histogram | End-to-end Authorize() latency |
| `authorize_errors_total{error_source}` | Counter | Errors by source (backend, identity_resolution) |
| `authz_type_info{type}` | Gauge | Active authorization mode |
| `external:errors{grpc_code}` | Counter | External backend errors by gRPC status code |
| `external:authorize_duration` | Histogram | External backend call latency |
| `external:fail_open_activated` | Counter | Fail-open bypass events |
| `external:connection_state` | Gauge | gRPC connection state to external backend |

### Alerts

When [alerting is enabled]({{< relref "operations/monitoring#alerting" >}}), the following authorization-specific alerts are available:

| Alert | Severity | Condition |
|-------|----------|-----------|
| `UnionCPAuthorizerExternalErrors` | Warning | External backend errors >0.1/s for 5 minutes |
| `UnionCPAuthorizerFailOpenActive` | Critical | Fail-open is actively bypassing authorization |
| `UnionCPAuthorizerHighDenyRate` | Warning | Authorization deny rate exceeds 50% for 10 minutes |

## Verification

After configuring authorization, verify it's working:

1. **Check the authorization component is running:**

```shell
kubectl get pods -n <controlplane-namespace> -l app.kubernetes.io/name=authorizer
```

2. **Verify the authorization mode in logs:**

```shell
kubectl logs -n <controlplane-namespace> deployment/authorizer | grep "Authz client config"
# Expected: Authz client config: type=External (or Noop, UserClouds)
```

3. **For External mode, verify connectivity:**

```shell
kubectl logs -n <controlplane-namespace> deployment/authorizer | grep "external authorization"
# Expected: Initializing an external authorization proxy service with endpoint ...
```

4. **Verify from the console:** Navigate to the {{< key product_name >}} console and confirm you can view projects and runs without errors.

5. **Verify from the CLI:** Trigger a workflow execution to confirm the non-browser flow works:

```shell
uctl get project
uctl create execution --project <project> --domain development --launch-plan <launch-plan>
```

6. **For External mode, verify service account access:** Monitor the external server logs for requests from the internal platform service accounts (Apps 3, 4, 5). Ensure all are receiving `ALLOWED` decisions.

## Troubleshooting

### All requests denied

- **Check service account mappings** — the most common cause is that the internal platform service accounts (Apps 3, 4, 5) are not granted permissions in the external server. Check the external server logs for `DENIED` decisions with service account subjects.
- Check that the external authorization server is running and reachable
- Verify the `grpcConfig.host` endpoint is correct (use `dns:///` prefix for DNS-based resolution)
- Temporarily set `failOpen: true` to confirm the issue is with the external backend

### Dataplane cannot register or heartbeat

The operator (App 4) needs `ACTION_MANAGE_CLUSTER` permission. Check:

```shell
kubectl logs -n <controlplane-namespace> deployment/authorizer | grep "MANAGE_CLUSTER"
```

If you see denied decisions for the operator's client ID, add it to your external server's permission configuration.

### Workflows fail to launch child tasks

The EAGER service account (App 5) needs `ACTION_CREATE_FLYTE_EXECUTIONS` and `ACTION_REGISTER_FLYTE_INVENTORY`. Check:

```shell
kubectl logs -n <controlplane-namespace> deployment/authorizer | grep "<EAGER_CLIENT_ID>"
```

### "Owned By: Unknown" in the console

The `preferred_username` claim is not configured in your identity provider. See [Authentication — Authorization server setup]({{< relref "authentication#authorization-server-setup" >}}).

### Authorization component crashlooping

- Check logs: `kubectl logs -n <controlplane-namespace> deployment/authorizer`
- Verify the `type` field is a valid value (`Noop`, `External`, or `UserClouds` for Union RBAC)
- Ensure the `externalClient.grpcConfig.host` is set when using `External` mode

### High latency on API calls

- Check `external:authorize_duration` metrics in the Grafana dashboard
- The authorization backend is on the critical path — external backend latency directly impacts API response times
- Consider reducing `perRetryTimeout` or setting `maxRetries: 0` for fail-fast behavior

### Connection errors to external backend

- Check `external:errors{grpc_code}` metrics for the failure mode:
  - `Unavailable`: Network connectivity issue — verify the service endpoint and port
  - `DeadlineExceeded`: Timeout — the external server is too slow to respond
  - `Internal`/`Unknown`: Application error in the external server
- Use `insecure: true` for plaintext connections within the cluster
- Use `insecureSkipVerify: true` only for testing with self-signed certificates

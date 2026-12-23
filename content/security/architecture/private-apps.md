---
title: Private apps
description: Serve a cluster's apps only on your private network, through an internal load balancer instead of the public tunnel.
icon: shield-lock
weight: 6
variants: -flyte +union
---

# Private apps

Private apps keeps a cluster's apps off the public internet. The control plane publishes no public hostname for them, and the data plane serves them through an internal load balancer that only your private network can reach. Use it when apps and model endpoints must be reachable only by users and services inside your corporate network.

Private apps applies to [Self-Managed](../../deployment/selfmanaged/_index) data planes. Requires data plane Helm chart `2026.12.4` or later, and a control plane that supports private apps. A control plane that doesn't support it ignores the setting and keeps publishing the apps hostnames; the [verification](#verification) steps catch this.

## How apps are reached

Apps on a cluster are served at `*.apps.<cluster>.dp.<tenant-host>`. One cluster in the organization can also serve the tenant-wide hostname `*.apps.<tenant-host>`.

By default, the control plane publishes those hostnames: it creates a public DNS record for each and routes it through the cluster's tunnel to the Envoy router in your cluster. With private apps, the control plane publishes neither hostname for the cluster. It creates no DNS record and no tunnel route, so a request from outside your network has nowhere to go.

| | Default | Private apps |
|---|---|---|
| DNS for the apps hostname | Public record created by the control plane | Private record that you create |
| Path to the cluster | Cloudflare edge, then the cluster's tunnel | Internal load balancer in your VPC |
| TLS termination | Cloudflare edge | Kourier gateway in your cluster, with your certificate |
| Reachable from | Public internet | Your private network only |
| Authentication | SSO or API key on every endpoint by default | Unchanged |

```
[Browser or client on the corporate network]
        │   resolves *.apps.<cluster>.dp.<tenant-host> through your private DNS
        ▼
[Internal load balancer]              ─ created by the data plane Helm chart (on supported environments),
        │                               reachable only from your private network
        ▼
[Kourier gateway (Envoy)]             ★ in your cluster: terminates TLS with your
        │                               certificate, then authenticates the request
        │                               against Union.ai identity
        ▼
[App pods]                            ─ inside your cluster
```

## What stays the same

- **Authentication and authorization.** The Kourier gateway authenticates and authorizes every app request the same way as on the default path: SSO for browsers and API keys for programmatic access.
- **Deploying apps.** You deploy and manage apps with the same SDK, CLI and UI.
- **Everything other than app traffic.** Private apps only changes how app endpoints are reached. Access to run data, logs and uploads at `<cluster>.dp.<tenant-host>` keeps its existing path. To restrict that path to your network as well, see [Sovereign Data Plane](./sovereign-data-plane).

## What you provide

- **A private network path.** Users and services reach the cluster's VPC from the corporate network over a VPN or an interconnect.
- **A TLS certificate** for `*.apps.<cluster>.dp.<tenant-host>`, stored as a Kubernetes TLS secret in the data plane namespace. Every client that opens an app must trust the issuing CA. The hostname must stay under your tenant host: browser sign-in to an app relies on it.
- **A private DNS record** for `*.apps.<cluster>.dp.<tenant-host>` that resolves to the internal load balancer's address, served to the corporate network. Workloads in the cluster's VPC that call an app by its hostname need the same record.
- **A path to your tenant host for sign-in.** An app that needs sign-in redirects the browser to your tenant host, which stays on the public internet. Clients must be able to reach it. With a split-tunnel VPN this needs nothing extra. With a full-tunnel VPN, your proxy or firewall must allow the tenant host, or sign-in doesn't complete.
- **Per-cluster app URLs.** The apps on a private cluster must be given URLs under `*.apps.<cluster>.dp.<tenant-host>`. By default, app URLs use the tenant-wide `*.apps.<tenant-host>`, which a private cluster doesn't serve. See [Use per-cluster app URLs](../../deployment/selfmanaged/configuration/private-apps#use-per-cluster-app-urls).

The data plane Helm chart creates the load balancer as a Kubernetes `LoadBalancer` Service. Your cluster needs a load balancer integration that provisions it: on GKE and AKS it's built in, and on EKS it's the AWS Load Balancer Controller.

To set it up, see [Configure private apps](../../deployment/selfmanaged/configuration/private-apps).

## Verification

### App reachability

**Reviewer focus:** Confirm that the cluster's apps are reachable only from inside the corporate network.

**How to verify:**

1. From a host outside the corporate network, request an app's URL. The name should not resolve. On a cluster that served apps publicly before, the name can still resolve on public DNS; the request then returns `404` and never reaches the app.

2. From a host inside the corporate network, the same request should reach the app, subject to Union authentication.

3. Confirm that the load balancer has no public address:

   ```bash
   kubectl -n <namespace> get service union-operator-gateway-public
   ```

   The external address should be in a private range of your VPC, or an internal load balancer hostname.

### Identity continues to gate access

**Reviewer focus:** Confirm that being on the corporate network is not sufficient to open an app.

**How to verify:**

1. From a host inside the corporate network with no Union credentials, request an app that doesn't allow anonymous access. The app should not be served: a browser is sent to sign in, and a programmatic request is denied.

2. With valid Union credentials, the request should succeed.

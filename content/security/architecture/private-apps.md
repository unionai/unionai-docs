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
| TLS termination | Cloudflare edge | Envoy router in your cluster, with your certificate |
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
- **Per-cluster app URLs.** The apps on a private cluster must be given URLs under `*.apps.<cluster>.dp.<tenant-host>`. By default, app URLs use the tenant-wide `*.apps.<tenant-host>`, which a private cluster doesn't serve. See [Use per-cluster app URLs](#use-per-cluster-app-urls).

The data plane Helm chart creates the load balancer. You don't provision one yourself.

## Configure the Helm values

Add the following to your data plane values:

```yaml
tunnelService:
  apps:
    # Publish no apps hostname for this cluster through the tunnel.
    enable: false

gateway:
  publicLoadBalancer:
    enabled: true
    # Certificate for *.apps.<cluster>.dp.<tenant-host>
    tlsSecretName: <apps-tls-secret>
    # Make the load balancer internal. The annotation depends on your cloud.
    annotations:
      networking.gke.io/load-balancer-type: Internal
```

| Value | Effect |
|---|---|
| `tunnelService.apps.enable` | When `false`, the control plane publishes no apps hostname for the cluster: neither `*.apps.<cluster>.dp.<tenant-host>` nor `*.apps.<tenant-host>`. |
| `gateway.publicLoadBalancer.enabled` | Creates a `LoadBalancer` Service in front of the Envoy router. |
| `gateway.publicLoadBalancer.annotations` | Annotations for that Service. Set your cloud's internal load balancer annotations here. |
| `gateway.publicLoadBalancer.tlsSecretName` | Name of the TLS secret for the apps wildcard hostname. The chart doesn't create the secret. |

> [!WARNING]
> The load balancer is internal only if you set your cloud's annotation. `gateway.publicLoadBalancer.enabled` on its own can create an internet-facing load balancer.

The internal load balancer annotations for each cloud:

| Cloud | Annotations |
|---|---|
| Google Cloud (GKE) | `networking.gke.io/load-balancer-type: Internal` |
| AWS (EKS, AWS Load Balancer Controller) | `service.beta.kubernetes.io/aws-load-balancer-type: external` and `service.beta.kubernetes.io/aws-load-balancer-scheme: internal` |
| Azure (AKS) | `service.beta.kubernetes.io/azure-load-balancer-internal: "true"` |

## Create the private DNS record

After the chart is installed, read the load balancer's address:

```bash
kubectl -n <namespace> get service union-operator-gateway-public \
  -o jsonpath='{.status.loadBalancer.ingress[0]}'
```

Create a wildcard record for `*.apps.<cluster>.dp.<tenant-host>` in your private DNS that points at that address.

Scope the private zone to `apps.<cluster>.dp.<tenant-host>`. The rest of your tenant host, including the UI and the control plane API, stays on public DNS.

Don't add a private record for `<cluster>.dp.<tenant-host>` itself. That hostname stays on its existing path, and the internal load balancer doesn't serve it. The operator checks it from inside the cluster, so a private record that points it at the load balancer makes that check fail, and the control plane stops sending work to the cluster.

The load balancer gets a different address if its Service is deleted and recreated. If every app on the cluster times out after an upgrade, compare the Service's address with your DNS record.

## Use per-cluster app URLs

Set the `app.app_dns_strategy` setting to `dataplane_specific` so that each app gets the URL of the cluster it runs on, `https://<app>.apps.<cluster>.dp.<tenant-host>`. Put the setting in a file:

```yaml
app.app_dns_strategy: dataplane_specific
```

Apply it to the organization:

```bash
flyte edit settings --from-file app-dns.yaml
```

To apply it only to the projects and domains whose apps run on the private cluster, add `--project` and `--domain`. Apps under the default `shared` strategy keep the tenant-wide URL.

The setting takes effect when an app is next placed on a cluster. Running apps keep their current URL until you stop and start them, or deploy them again.

## Move an existing cluster

Setting `tunnelService.apps.enable` to `false` on a cluster that already served apps publicly removes the tunnel routes. It doesn't delete the public DNS records the control plane created earlier. Those names keep resolving on public DNS to an endpoint that answers `404`, and your private DNS overrides them inside the corporate network.

Apps that were running before you changed `app.app_dns_strategy` keep their old URL. Stop and start them, or deploy them again, to give them a per-cluster URL.

If an app answers `404` from inside the corporate network, the client resolved the public record. Check that the client uses your private DNS for `apps.<cluster>.dp.<tenant-host>`.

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

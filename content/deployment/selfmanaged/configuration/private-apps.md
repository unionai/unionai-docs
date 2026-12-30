---
title: Private apps
description: Serve a cluster's apps through an internal load balancer instead of the public tunnel.
icon: shield-lock
weight: 9
variants: -flyte +union
---

# Private apps

Private apps keeps a cluster's apps off the public internet and serves them through an internal load balancer that only your private network can reach. This page covers the setup. For how it works and what you need before you start, see [Private apps](../../../security/architecture/private-apps) in the security architecture.

## Configure the Helm values

Add the following to your data plane values. The chart must be version `2026.12.4` or later.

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
| `gateway.publicLoadBalancer.enabled` | Creates a `LoadBalancer` Service in front of the Kourier gateway. |
| `gateway.publicLoadBalancer.annotations` | Annotations for that Service. Set your cloud's internal load balancer annotations here. |
| `gateway.publicLoadBalancer.tlsSecretName` | Name of the TLS secret for the apps wildcard hostname. The chart doesn't create the secret. |

> [!WARNING]
> The load balancer is internal only if you set your cloud's annotation. `gateway.publicLoadBalancer.enabled` on its own can create an internet-facing load balancer.

> [!WARNING]
> The load balancer also listens on port 80 without TLS, and apps answer there too. An API key sent to an app over port 80 crosses your network unencrypted. Block port 80 to the load balancer with your cloud's firewall or security group rules, so that clients can reach apps only on port 443.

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

Don't add a private record for `<cluster>.dp.<tenant-host>` itself. That hostname stays on its existing path, and the internal load balancer doesn't serve it. The operator checks it from inside the cluster, so a private record that points it at the load balancer makes that check fail, and the control plane stops sending work to the cluster. The exception is a [Sovereign Data Plane](../../../security/architecture/sovereign-data-plane#setup), where the hostname gets a private record that points at a separate load balancer.

The load balancer gets a different address if its Service is deleted and recreated. If every app on the cluster times out after an upgrade, compare the Service's address with your DNS record.

## Use per-cluster app URLs

Set the organization's `app.app_dns_strategy` setting to `dataplane_specific` so that each app gets the URL of the cluster it runs on, `https://<app>.apps.<cluster>.dp.<tenant-host>`.

Open the organization's settings in your editor:

```bash
flyte edit settings
```

Find `app.app_dns_strategy`, remove the `#` in front of it, and set it to `dataplane_specific`:

```yaml
app.app_dns_strategy: dataplane_specific
```

Save and close the editor. The CLI shows the change and asks you to confirm it.

To make the change from a script instead, export the organization's settings, set the key in the exported file, and apply that file:

```bash
flyte get settings -o org-settings.yaml
# Set app.app_dns_strategy: dataplane_specific in org-settings.yaml
flyte edit settings --from-file org-settings.yaml
```

> [!WARNING]
> `flyte edit settings --from-file` replaces the settings the organization overrides, and applies without asking you to confirm. A file that contains only `app.app_dns_strategy` clears the organization's other settings, except `app.disallow_anonymous`, which keeps its stored value. Always start from the exported file.

This applies to apps on every cluster in the organization. Apps on clusters that still serve apps publicly also move to their cluster's URL, which those clusters publish, so they keep working; links to their old tenant-wide URL stop reaching them.

The setting takes effect when an app is next placed on a cluster. Running apps keep their current URL until you deactivate and reactivate them.

## Move an existing cluster

Before switching, set `ingress.serving.enabled: false` if the chart's serving Ingress is enabled, and remove any other public app ingress. Disabling the tunnel does not disable those entry points.

Setting `tunnelService.apps.enable` to `false` on a cluster that already served apps publicly removes the tunnel routes. It doesn't delete the public DNS records the control plane created earlier. Those names keep resolving on public DNS to an endpoint that answers `404`, and your private DNS overrides them inside the corporate network.

Apps that were running before you changed `app.app_dns_strategy` keep their old URL. Deactivate and reactivate them to give them a per-cluster URL.

If an app answers `404` from inside the corporate network, the client resolved the public record. Check that the client uses your private DNS for `apps.<cluster>.dp.<tenant-host>`.

## Verify

To confirm that apps are reachable only from your network and that sign-in still gates them, follow the [verification steps](../../../security/architecture/private-apps#verification).

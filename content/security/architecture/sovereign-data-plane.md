---
title: Sovereign Data Plane
description: An Enterprise option that replaces the management tunnel with a load balancer reachable only from the customer network.
icon: bank
weight: 5
variants: -flyte +union
---

# Sovereign Data Plane

The Sovereign Data Plane is an Enterprise-tier deployment option that replaces the Direct-to-Data-Plane tunnel with a customer-managed load balancer inside the customer's VPC, reachable only from inside the customer's corporate network. In this mode, **the data plane is unreachable from any third-party network -- including Cloudflare's -- and Union.ai employees cannot reach customer data even with full Union.ai credentials.**

This is a strictly stronger network perimeter than the default tier. The identity perimeter (Union RBAC and SSO) is unchanged, and every visualization feature -- input/output inspection, log streaming, auxiliary UIs -- continues to work for users who are connected to the corporate network.

## When to use it

The Sovereign Data Plane is intended for organizations whose threat model assumes the vendor itself may be compromised, or whose security policy is "no third-party network can ever reach our data plane." Typical drivers:

- **Regulated industries** (finance, healthcare, defense, life sciences) where the data trust boundary must terminate at the customer's network perimeter.
- **Organizations that do not trust Cloudflare** for the data path. Under the default tier, Cloudflare terminates TLS at the tunnel edge; under the Sovereign Data Plane tier this hop is removed entirely.
- **High-scale model serving** where the serving endpoints must remain entirely inside the customer's cloud and reachable only by internal applications.

The Sovereign Data Plane is available on the Enterprise tier on customer request. The default tier is the only option on Starter and Team.

## How it differs from the default

| | Default (Direct-to-Data-Plane) | Sovereign Data Plane |
|---|---|---|
| Client → data plane path | Direct-to-Data-Plane tunnel terminating at the Envoy router inside the customer's cluster | Customer-managed load balancer inside the customer's VPC, terminating at the same Envoy router |
| Reachable from | Public internet, gated by Cloudflare, Envoy authentication, and `dataproxy` RBAC | Only from inside the customer's corporate network (VPN) |
| TLS termination | Cloudflare edge, then mTLS to the data plane | Customer-controlled, end-to-end inside the VPC |
| Who can reach the data plane network | Any authenticated, RBAC-authorized user | Only users on the customer's VPN |
| Union.ai employee access to data | Possible only if granted access by customer for support purposes and authenticated by RBAC with full audit trails | **Not possible** without being on the customer's VPN |
| Setup ownership | Provisioned and managed by Union.ai | Customer's SRE/DevOps team stands up the load balancer; Union.ai deploys the data plane behind it |

## What stays the same

Switching to the Sovereign Data Plane changes the **network** perimeter only. Everything else carries over from the default architecture:

- **Identity and access control.** Union RBAC and SSO continue to authenticate and authorize every request. The Envoy router inside the customer's cluster authenticates every data-path request, and the `dataproxy` service enforces RBAC on it by asking the control plane's authorizer, just as in the default tier.
- **Visualization features.** Workflow inputs and outputs, live and persisted logs, reports, Ray and Spark dashboards, and the in-task debugger all continue to work, served directly from the data plane.
- **Two-plane separation.** The control plane still orchestrates runs and holds metadata; the data plane still holds and serves all customer data.
- **Data residency.** All customer data continues to reside in the customer's chosen cloud account and region. No customer data ever transits Union infrastructure under either tier.
- **`dataproxy` service.** The data plane `dataproxy` service that handles signed URL generation, log fetching, I/O retrieval, and auxiliary UI proxying is the same component under both tiers.

## Topology

The Sovereign Data Plane request flow mirrors the default tier with one substitution: the Direct-to-Data-Plane tunnel is replaced by a customer-managed load balancer.

```
[Authenticated client on corporate VPN]
        │
        ▼
[Customer-managed load balancer]      ─ inside the customer's VPC,
        │                               reachable only from the corporate VPN
        ▼
[Envoy router (data plane)]           ★ AuthN against Union identity
        │
        ▼
[Dataproxy service (data plane)]      ★ RBAC enforced on every request,
        │                               decided by the control plane's authorizer
        ▼
[Object store · KMS · logs ·          ─ customer IAM / Workload Identity /
 k8s API · auxiliary UIs]               customer-managed KMS
```

The data plane never accepts a connection from any third-party network. The load balancer is configured as internal-only, so only hosts inside the customer's corporate network can reach it. Union.ai's control plane continues to communicate with the data plane only over the outbound-only direct gRPC channel for orchestration metadata; no customer data flows on that channel.

## Setup

You put an internal load balancer in front of the Envoy router, give it a certificate for the cluster's data plane hostname, and resolve that hostname to it in your private DNS. The Union.ai UI, CLI, and SDK keep using the same hostname, so users change nothing. Union Solutions Engineering works with you on the rollout, and takes the hostname off the tunnel with you as the [last step](#5-take-the-hostname-off-the-tunnel).

These steps use the following placeholders:

| Placeholder | Meaning |
|---|---|
| `<cluster>` | The cluster's name in Union.ai, the `clusterName` value of the data plane Helm chart |
| `<tenant-host>` | Your tenant endpoint without the scheme, for example `<tenant>.hosted.unionai.cloud` |
| `<namespace>` | The namespace the data plane is installed in |

Clients reach the data plane at `<cluster>.dp.<tenant-host>`. Each cluster has its own hostname, so repeat the setup for each cluster.

### Before you start

You need:

- **A private network path** from the corporate network to the cluster's VPC, over a VPN or an interconnect.
- **Private DNS** that serves both the corporate network and the cluster's own VPC. The data plane operator connects to the hostname from inside the cluster.
- **A TLS certificate** for `<cluster>.dp.<tenant-host>`. When the hostname is under a Union.ai domain, you can't complete a public CA's domain validation yourself, so issue the certificate from your private CA. Every client must trust that CA: browsers, machines that run the `flyte` CLI or SDK, and the [data plane operator](#3-trust-a-private-ca).
- **A path to your tenant host.** Sign-in, the UI, and the control plane API stay at `<tenant-host>`, outside your network. If your VPN routes all traffic, allow `<tenant-host>` through your proxy or firewall.

### 1. Create the internal load balancer

The data plane Helm chart runs the Envoy router behind a `ClusterIP` Service named `union-operator-gateway`. Its port `8888` serves the data path over plain HTTP. The load balancer in front of it must:

- Have a private address only.
- Listen on port 443 and terminate TLS with your certificate.
- Pass the `Host` header through unchanged. Envoy serves the data path only for `<cluster>.dp.<tenant-host>`, and answers signed-in requests for any other hostname with `404`.
- Allow WebSocket upgrades, which the Ray, Spark, and Dask dashboards use.
- Allow long-lived responses and large request bodies, for log streams and input uploads.

On EKS with the AWS Load Balancer Controller, create a Network Load Balancer with a TLS listener. Import your certificate into AWS Certificate Manager first, then apply this Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: union-data-plane-internal
  namespace: <namespace>
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-scheme: internal
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-ssl-cert: <acm-certificate-arn>
    service.beta.kubernetes.io/aws-load-balancer-ssl-ports: "443"
    service.beta.kubernetes.io/aws-load-balancer-backend-protocol: tcp
    service.beta.kubernetes.io/aws-load-balancer-alpn-policy: HTTP2Preferred
spec:
  type: LoadBalancer
  # The corporate network and the cluster's VPC.
  loadBalancerSourceRanges:
    - <corporate-cidr>
    - <vpc-cidr>
  selector:
    app: gateway
  ports:
    - name: https
      port: 443
      targetPort: 8888
      protocol: TCP
```

On GKE and AKS, a `LoadBalancer` Service passes TCP through and can't terminate TLS. Use an ingress controller that is itself exposed only on an internal load balancer. This example is for ingress-nginx:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: union-data-plane-internal
  namespace: <namespace>
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-buffering: "off"
spec:
  ingressClassName: <internal-ingress-class>
  tls:
    - hosts:
        - <cluster>.dp.<tenant-host>
      secretName: <tls-secret>
  rules:
    - host: <cluster>.dp.<tenant-host>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: union-operator-gateway
                port:
                  number: 8888
```

> [!WARNING]
> Port `8888` is unencrypted. Expose it only through a listener that terminates TLS, and check that the load balancer has no public address before you continue.

### 2. Create the private DNS record

In your private DNS, create a record for `<cluster>.dp.<tenant-host>` that points at the load balancer: a `CNAME` or alias to its hostname on AWS, or an `A` record for its private address elsewhere.

Scope the private zone to `<cluster>.dp.<tenant-host>`. A private zone for all of `<tenant-host>` would hide the public records for the UI and the control plane API.

### 3. Trust a private CA

Skip this step if a public CA issued the certificate.

When the data plane operator starts, it makes a TLS connection to `<cluster>.dp.<tenant-host>` and reports the endpoint as ready once the handshake succeeds. The control plane sends clients to the cluster only after that. If the operator doesn't trust the certificate, the endpoint never becomes ready.

Store the CA certificate in a ConfigMap:

```bash
kubectl -n <namespace> create configmap corporate-ca --from-file=ca.crt=<ca-file>
```

Then add it to the operator in your data plane Helm values, and upgrade the release:

```yaml
operator:
  podEnv:
    - name: SSL_CERT_DIR
      value: /etc/corporate-ca
  additionalVolumes:
    - name: corporate-ca
      configMap:
        name: corporate-ca
  additionalVolumeMounts:
    - name: corporate-ca
      mountPath: /etc/corporate-ca
      readOnly: true
```

The operator trusts this CA in addition to the public CAs in its image.

### 4. Test the private path

From a host on the corporate network, check the name, the certificate, and the response:

```bash
dig +short <cluster>.dp.<tenant-host>
curl -sS -o /dev/null -w '%{http_code}\n' https://<cluster>.dp.<tenant-host>/
```

The name resolves to a private address. The request has no credentials, so Envoy denies it with `401`. If `curl` reports a certificate error, the host doesn't trust the issuing CA.

Restart the operator so that it checks the endpoint over the private path:

```bash
kubectl -n <namespace> rollout restart deployment union-operator
```

Then submit a run from the corporate network and open its inputs, outputs, and logs in the UI. If these requests fail with `404`, check that the load balancer passes the `Host` header through unchanged.

### 5. Take the hostname off the tunnel

Private DNS moves clients on your network to the load balancer. It doesn't close the tunnel: until this step is complete, `<cluster>.dp.<tenant-host>` still resolves on public DNS and is served through the Direct-to-Data-Plane tunnel.

Complete this step with Union Solutions Engineering, after the private path passes its tests.

> [!WARNING]
> Don't set `operator.enableTunnelService: false` in the Helm values on your own. The control plane uses the tunnel's status to choose a cluster for uploads and secrets, so those requests fail if the tunnel stops before Union.ai has prepared your organization.

### Apps

[Apps](../../user-guide/apps/_index) are served at separate hostnames, `*.apps.<cluster>.dp.<tenant-host>` and `*.apps.<tenant-host>`, and the load balancer above doesn't serve them. To keep apps off the public internet too, serve them through an internal load balancer of their own. See [Private apps](./private-apps) for how that works, and [Configure private apps](../../deployment/selfmanaged/configuration/private-apps) for the setup.

## Trade-offs

The Sovereign Data Plane is strictly stronger than the default tier on network reachability, but comes with operational responsibilities the default tier does not have:

- **Customer owns the load balancer.** Provisioning, scaling, TLS certificate rotation, and high availability are the customer's responsibility, the same as for any other internal service in their VPC.
- **VPN coverage drives user reach.** Users who need to inspect runs from outside the corporate network (for example, working from a personal device, or after a VPN outage) cannot reach the data plane. The default tier's Cloudflare path is reachable from anywhere with internet access.
- **No emergency Union.ai access.** Under the default tier, Union.ai support personnel who have been granted access to specific projects can help diagnose customer issues by inspecting the same surfaces that the customer sees. Under the Sovereign Data Plane, that path is closed: Union.ai support can no longer see the data plane. Operations teams should know that emergency Union.ai access is unavailable before adopting the Sovereign Data Plane.

## Verification

### Network reachability

**Reviewer focus:** Confirm that the data plane is reachable only from inside the customer's corporate network and not from the public internet or any third-party network.

**How to verify:**

1. From a host outside the corporate VPN, attempt to resolve the data plane's load balancer hostname. The resolution should return a private RFC 1918 address (or fail entirely), and any connection attempt should fail.

2. From a host inside the corporate VPN, the same resolution and connection should succeed, subject to Union authentication at the Envoy router and RBAC at the `dataproxy` service.

3. Inspect the load balancer configuration in the customer's cloud console to confirm it is provisioned as internal-only:

   ```bash
   # AWS example
   aws elbv2 describe-load-balancers --names <lb-name> \
     --query 'LoadBalancers[].Scheme'
   ```

   The scheme should be `internal`, not `internet-facing`.

4. Inspect VPC Flow Logs to confirm there is no inbound traffic to the data plane cluster from Cloudflare IP ranges, Union IP ranges, or the public internet.

### Identity continues to gate access

**Reviewer focus:** Confirm that being on the corporate VPN is necessary but not sufficient -- Union identity and RBAC still gate every data-path request.

**How to verify:**

1. From a host inside the corporate VPN with no Union credentials, attempt to access a data-path endpoint. The request should be denied at the Envoy router (HTTP 401 or 403).

2. With valid Union credentials but an RBAC role that does not authorize the target resource, attempt the same request. It should be denied (HTTP 403).

3. With valid Union credentials and an authorized RBAC role, the request should succeed.

4. Inspect Union's authorization-service logs (or equivalent) to confirm that every data-path request through the load balancer was authenticated against a Union identity and evaluated against the RBAC policy.

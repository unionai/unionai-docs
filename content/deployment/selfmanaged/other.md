---
title: Prepare other infrastructure
description: Collect the object storage, image registry, and credential details for a data plane on-premises or on infrastructure from more than one provider, before you connect it from the Union.ai UI.
icon: server
weight: 4
variants: -flyte +union
---

# Prepare other infrastructure

> [!NOTE] Early access
> The **Other** provider in **Connect your cluster** is in early access and is not turned on for every organization. Where it isn't, the **Other** tile shows **Coming soon**. To use it, talk to your Union.ai solutions team.

Use this page when your data plane doesn't run on a single cloud's services: an on-premises cluster, a Kubernetes distribution such as OpenShift, or a cluster on one provider with storage on another. It tells you what the **Other** forms in [Connect your cluster](./connect-a-cluster) ask for, and where to find those values in common systems.

## How the Other provider differs

The [AWS](./aws/_index), [GCP](./gcp/_index), and [Azure](./azure/_index) pages each provision a matched set from one cloud: the cluster, a bucket, a secret store, a registry, and the workload identities that let Union.ai's services use them without long-lived keys.

With **Other**, there is no cloud account for those identities to come from. You bring a Kubernetes cluster and an S3-compatible object store, and you choose each one's provider separately:

| Component | AWS, GCP, or Azure | Other |
|---|---|---|
| Kubernetes cluster | EKS, GKE, or AKS | Any cluster that meets the [cluster requirements](./infrastructure-recommendations/generic#kubernetes-cluster), on-premises or at any provider |
| Object storage | S3, Cloud Storage, or Blob Storage | Any S3-compatible store, such as Ceph, MinIO, Cloudflare R2, or Amazon S3 |
| Access to object storage | Workload identity | An access key pair in a Kubernetes Secret you create. Union.ai receives only the Secret's name and namespace. |
| Runtime secrets | Secrets Manager, Secret Manager, or Key Vault | Kubernetes Secrets in the cluster. The form doesn't ask for a secret store. |
| Image registry | ECR, Artifact Registry, or ACR | Any registry, given as a host and repository. Optional. |

Record each component's provider on its own. A cluster on GCP doesn't mean its storage is on GCP.

The forms take only the values below. If your setup needs something they have no field for, such as registry credentials or a private certificate authority, collect it in the [inventory for your solutions team](#inventory-for-your-solutions-team) and give it to them before you connect the cluster.

## What the forms ask for

**Create a cluster pool**, with **Other** selected:

| Field | Value |
|---|---|
| **Object store** | The bucket, as `s3://<bucket-name>`. A key prefix after the bucket name is not supported. Union.ai keeps metadata and fast-registration uploads in this one bucket. |
| **Object store endpoint** | The URL of the store's S3-compatible API, as the cluster reaches it, with its scheme: `https://` or `http://`. `http://` is accepted, for example `http://minio.minio.svc.cluster.local:9000`, but then the data plane turns SSL off and task data and code bundles travel between the cluster and the store unencrypted. Use `https://` where the store serves it. The data plane always sends path-style requests (`<endpoint>/<bucket>/<key>`), so the store must accept them. |
| **Image registry** | Optional. The registry host and repository that built images are pushed to and pulled from, without a scheme, for example `registry.internal:5000/union`. |

**Register a cluster**, for a pool created with **Other**:

| Field | Value |
|---|---|
| **Namespace** | The namespace the data plane installs into. Leave it empty to use `union`. |
| **Object store credentials secret name** | The name of a Kubernetes Secret in that namespace that holds the store's access key pair, for example `storage-credentials`. |

The Secret must exist before you install the agent. It needs the keys `access_key_id` and `secret_key`. The form shows a command that creates it:

```bash
kubectl create namespace union --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret generic 'storage-credentials' \
  --namespace union \
  --from-literal=access_key_id=<your-access-key> \
  --from-literal=secret_key=<your-secret-key>
```

The form fills in the namespace and Secret name you entered. Replace `<your-access-key>` and `<your-secret-key>` with a key pair that can read and write the bucket. The key pair stays in your cluster, but not only in this Secret: the current data plane release writes it in plain text into the ConfigMaps of its services, and into the environment variables `FLYTE_AWS_ACCESS_KEY_ID` and `FLYTE_AWS_SECRET_ACCESS_KEY` of the pods that run your tasks. Anyone who can read ConfigMaps in the data plane's namespace, or inspect a task pod, can read the key pair. Use a key pair that gives access to this one bucket only. If your credentials live in a secret manager, deliver the Secret from there instead. See [Deliver the storage credentials](#deliver-the-storage-credentials).

## Find the object storage values

Collect three things for any store: the bucket name, the API endpoint, and an access key pair for the bucket.

### Ceph through Rook

Rook serves object storage through the Ceph Object Gateway (RGW). Check that your Ceph installation has object storage, not only block or file storage.

If the bucket comes from an ObjectBucketClaim (OBC), its ConfigMap has the bucket name and endpoint:

```bash
kubectl get objectbucketclaims -A
kubectl -n <obc-namespace> get configmap <obc-name> \
  -o jsonpath='{.data.BUCKET_NAME}{"\n"}{.data.BUCKET_HOST}{"\n"}{.data.BUCKET_PORT}{"\n"}'
```

- Use `BUCKET_NAME`, not the claim's name, in **Object store**. Rook can generate a bucket name that differs from the claim.
- Build **Object store endpoint** from `BUCKET_HOST` and `BUCKET_PORT`. Ask your storage administrator whether the gateway serves `http` or `https`.
- The OBC's Secret, which has the same name as the claim, holds the key pair under `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. Union.ai doesn't read those keys. Copy the values into the Secret described above, under `access_key_id` and `secret_key`. They are base64-encoded in the claim's Secret, so decode them first:

```bash
kubectl -n <obc-namespace> get secret <obc-name> -o jsonpath='{.data.AWS_ACCESS_KEY_ID}' | base64 --decode
kubectl -n <obc-namespace> get secret <obc-name> -o jsonpath='{.data.AWS_SECRET_ACCESS_KEY}' | base64 --decode
```

If the bucket wasn't created through an OBC, ask the storage administrator for the bucket name, the RGW endpoint, and a key pair. See the [Rook object storage documentation](https://rook.io/docs/rook/latest/Storage-Configuration/Object-Storage-RGW/object-storage/).

### Cloudflare R2

R2 has an S3-compatible API, so it works without an AWS account.

1. In the Cloudflare dashboard, select the account and open **Storage & databases → R2 → Overview**. Select the bucket and copy its name.
2. Copy the endpoint labeled **S3 API**. It has the form `https://<account-id>.r2.cloudflarestorage.com`. Use the endpoint the dashboard shows for your bucket.
3. Create an R2 API token with read and write access to the bucket. Its **Access Key ID** and **Secret Access Key** are the key pair.

See [Cloudflare's S3 API guide for R2](https://developers.cloudflare.com/r2/get-started/s3/).

### Amazon S3 or another S3-compatible store

For Amazon S3 used from outside AWS, the endpoint is the bucket's regional endpoint, `https://s3.<region>.amazonaws.com`, and the key pair belongs to an IAM user with read and write access to the bucket. The forms have no region field, and the data plane's storage configuration uses the region `us-east-1`. Whether a bucket in another region works with that setting isn't confirmed, so for a bucket in another region, ask your solutions team before you connect the cluster. For any other store, ask its administrator for the bucket name, the S3 API endpoint, and a key pair.

## Deliver the storage credentials

The **Register a cluster** form gives a `kubectl create secret` command. If your organization keeps credentials in a secret manager, deliver the same Secret from there instead. What Union.ai reads is the same either way: a Secret with the name you enter in the form, in the data plane's namespace, with the keys `access_key_id` and `secret_key`.

The data plane reads the Secret when its chart is rendered, at install and upgrade, not while it runs. If you change the Secret, for example when External Secrets Operator syncs a rotated key pair, the running services keep the old key pair until the data plane is next rendered. Before you rotate the key pair, ask your solutions team how to apply the new one, and keep the old one valid until it is applied.

### External Secrets Operator

[External Secrets Operator](https://external-secrets.io/) copies values from a secret manager, such as HashiCorp Vault, into a Kubernetes Secret. Point an `ExternalSecret` at the stored key pair and name its target after the form's secret:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: storage-credentials
  namespace: union
spec:
  secretStoreRef:
    name: <your-secret-store>
    kind: ClusterSecretStore
  target:
    name: storage-credentials
  data:
    - secretKey: access_key_id
      remoteRef:
        key: <path-to-the-key-pair>
        property: access_key_id
    - secretKey: secret_key
      remoteRef:
        key: <path-to-the-key-pair>
        property: secret_key
```

The examples here use the `union` namespace. If you entered a different namespace in the form, use that one.

Replace `<your-secret-store>` with the `SecretStore` or `ClusterSecretStore` that connects to your secret manager. If it's a namespaced `SecretStore`, set `kind: SecretStore` and create it in the data plane's namespace. Replace `<path-to-the-key-pair>` with the secret's path in your secret manager. For Vault's KV version 2 engine, that's the logical path under the mount, such as `union/storage`, not the API path `kv/data/union/storage`.

Check that the Secret exists before you install the agent:

```bash
kubectl -n union get secret storage-credentials
```

### Reflector

[Reflector](https://github.com/emberstack/kubernetes-reflector) mirrors a Secret from one namespace into others. If the key pair already exists in another namespace with the keys `access_key_id` and `secret_key`, allow it to be mirrored into the data plane's namespace, then create the mirror there:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: storage-credentials
  namespace: union
  annotations:
    reflector.v1.k8s.emberstack.com/reflects: "<source-namespace>/<source-secret>"
type: Opaque
```

The source Secret needs the annotations `reflector.v1.k8s.emberstack.com/reflection-allowed: "true"` and `reflector.v1.k8s.emberstack.com/reflection-allowed-namespaces: "union"`, with the data plane's namespace in place of `union` if it differs. Reflector copies keys as they are, so the source must already use the key names Union.ai reads.

## Find the image registry value

The **Image registry** field takes a host and repository, without a scheme. Make sure the cluster's nodes can pull from it and the image builder can push to it.

### JFrog Artifactory

1. In Artifactory, select the Docker repository and open **Set Me Up**.
2. Copy the registry host and image path from the generated `docker pull` example, leaving out credentials. For `acme.jfrog.io/docker-local/team/image:tag`, the host is `acme.jfrog.io` and the repository key is `docker-local`.
3. Enter the host and repository in **Image registry**, for example `acme.jfrog.io/docker-local/union`.

A remote repository is a cache and can't take pushes. A virtual repository takes pushes only if it has a deployment target. Ask your registry administrator which repository accepts pushes. See [Artifactory Docker repositories](https://docs.jfrog.com/artifactory/docs/docker-repositories).

## Red Hat OpenShift

The data plane's image builder and app serving need OpenShift-specific settings, and OpenShift's Security Context Constraints apply to the pods Union.ai installs. Tell your solutions team the cluster runs OpenShift, and give them its version, the **Server Version** line of:

```bash
oc version
```

## Inventory for your solutions team

Complete one inventory for each cluster. Give references to credentials, such as a Secret's name or a path in your secret manager, never the credentials themselves. If a resource doesn't exist yet, write down the name it will have and mark it as pending.

| Component | Provider | What to record |
|---|---|---|
| Kubernetes | OpenShift, GKE, or another distribution | Distribution and version, and the namespace for the data plane |
| Object storage | Ceph, R2, S3, or another store | Bucket name, endpoint, and the name of the credentials Secret |
| Credentials delivery | `kubectl`, External Secrets Operator, Reflector, or another tool | Where the key pair comes from, and who keeps the Secret in sync |
| Image registry | Artifactory or another registry | Host and repository, which repository accepts pushes, how nodes authenticate to pull, and any private certificate authority |
| Single sign-on | Okta, Microsoft Entra ID, Ping Identity, JumpCloud, or another provider | The provider and protocol, SAML or OIDC. See [Single sign-on setup](../byoc/single-sign-on-setup/_index). |

When your inventory is complete, [connect your cluster](./connect-a-cluster).

---
title: OCI
description: Create the OKE cluster, Object Storage bucket, registry, and IAM access the data plane needs.
icon: database
weight: 4
variants: -flyte +union
---

# OCI infrastructure

This page walks you through creating the OCI resources needed for a Union data plane. If you already have these resources, skip to [Deploy the dataplane](../deploy/_index).

## OKE cluster

You need an OKE cluster running one of the most recent three minor Kubernetes versions. See [Infrastructure recommendations](../infrastructure-recommendations/_index) for networking and node pool guidance.

If you don't already have a cluster, create one via the [OCI Console](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengcreatingclusterusingoke.htm) or the OCI CLI:

```bash
export COMPARTMENT_ID=<YOUR_COMPARTMENT_OCID>
export REGION=<YOUR_OCI_REGION>              # e.g. us-ashburn-1
export VCN_ID=<YOUR_VCN_OCID>
export SUBNET_ID=<YOUR_KUBERNETES_API_SUBNET_OCID>

oci ce cluster create \
  --compartment-id ${COMPARTMENT_ID} \
  --name union-dataplane \
  --kubernetes-version v1.31.1 \
  --vcn-id ${VCN_ID} \
  --endpoint-subnet-id ${SUBNET_ID} \
  --region ${REGION}
```

> [!NOTE]
> The OKE cluster creation requires a pre-existing VCN and subnet. See the [OCI networking documentation](https://docs.oracle.com/en-us/iaas/Content/ContEng/Concepts/contengnetworkconfigexample.htm) for details on setting up the required network resources.

Union supports Autoscaling and the use of preemptible instances.

## Object storage

Each data plane uses OCI Object Storage buckets to store data used in workflow execution.
Union recommends the use of two buckets:

1. **Metadata bucket**: contains workflow execution data such as task inputs and outputs.
2. **Fast registration bucket**: contains the code bundles that `flyte deploy` and `flyte run` upload and copy into the Flyte task container at runtime. `--copy-style loaded_modules` and `--copy-style all` upload a bundle, as does `flyte deploy --copy-style custom`; with `none`, a bundle of just the files an environment lists in `include` is still uploaded. `flyte run --copy-style custom` fails before any bundle is built.

You can also choose to use a single bucket.

Create the buckets:

```bash
export BUCKET_PREFIX=union-dataplane   # choose a unique prefix within your tenancy

oci os bucket create \
  --compartment-id ${COMPARTMENT_ID} \
  --name ${BUCKET_PREFIX}-metadata \
  --region ${REGION}

oci os bucket create \
  --compartment-id ${COMPARTMENT_ID} \
  --name ${BUCKET_PREFIX}-fast-reg \
  --region ${REGION}
```

### CORS configuration

To enable the [Code Viewer](../configuration/code-viewer) in the Union UI, configure a CORS policy on your bucket(s). This allows the UI to securely fetch code bundles directly from storage.

OCI Object Storage CORS is configured via bucket settings. See the [OCI CORS documentation](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/managingbuckets_topic-CORS.htm) for details. Apply the following rule:

- **Allowed Origins:** `https://*.unionai.cloud`
- **Allowed Methods:** `GET`, `HEAD`
- **Allowed Headers:** `*`
- **Expose Headers:** `ETag`
- **Max Age Seconds:** `3600`

### Data retention

Union recommends using lifecycle policies on these buckets to manage storage costs. See [Data retention policy](../configuration/data-retention) for more information.

## Container Registry

Create an [OCI Container Registry (OCIR)](https://docs.oracle.com/en-us/iaas/Content/Registry/Concepts/registryoverview.htm) repository for Image Builder to push and pull container images:

```bash
oci artifacts container-repository create \
  --compartment-id ${COMPARTMENT_ID} \
  --display-name union-dataplane/imagebuilder \
  --is-public false
```

Note the repository path (e.g. `${REGION}.ocir.io/<TENANCY_NAMESPACE>/union-dataplane/imagebuilder`). You will reference it when configuring access below.

## Identity & access

Union services and workflow task pods need access to your Object Storage buckets and Container Registry.

### Object Storage: customer secret key

The data plane reaches Object Storage through its S3 Compatibility API with an access key and secret key. The Helm chart has no instance principal option for Object Storage, so you need a customer secret key.

#### 1. Generate a customer secret key

Create a [Customer Secret Key](https://docs.oracle.com/en-us/iaas/Content/Identity/Tasks/managingcredentials.htm#s3) for S3 Compatibility API access. The key acts as the user it belongs to, so that user needs a group policy that allows `read buckets` and `manage objects` on the metadata and fast registration buckets:

```bash
export USER_OCID=<YOUR_USER_OCID>

oci iam customer-secret-key create \
  --user-id ${USER_OCID} \
  --display-name union-dataplane-s3-compat
```

> [!NOTE]
> The command output contains the secret key value. Save it immediately; it cannot be retrieved again.

Put the user in an IAM group and create a policy for that group with two statements per bucket, for example `Allow group <GROUP_NAME> to read buckets in compartment id <COMPARTMENT_ID> where target.bucket.name='<BUCKET_PREFIX>-metadata'` and `Allow group <GROUP_NAME> to manage objects in compartment id <COMPARTMENT_ID> where target.bucket.name='<BUCKET_PREFIX>-metadata'`, and the same two statements for `<BUCKET_PREFIX>-fast-reg`.

You will configure these credentials in the Helm values file during deployment (see step 4 in [Deploy the dataplane](../deploy/_index)).

### Container Registry: dynamic group and policy

These steps apply only if your OKE worker nodes authenticate to OCIR with instance principals, for example to pull task images from a private OCIR repository. They don't give the data plane access to Object Storage.

#### 1. Create a dynamic group

Create a [Dynamic Group](https://docs.oracle.com/en-us/iaas/Content/Identity/Tasks/managingdynamicgroups.htm) matching your OKE worker nodes:

```bash
oci iam dynamic-group create \
  --compartment-id ${COMPARTMENT_ID} \
  --name union-dataplane-nodes \
  --description "OKE worker nodes for Union data plane" \
  --matching-rule "ALL {instance.compartment.id = '${COMPARTMENT_ID}'}"
```

#### 2. Create an IAM policy

Grant the dynamic group access to OCIR:

```bash
oci iam policy create \
  --compartment-id ${COMPARTMENT_ID} \
  --name union-dataplane-policy \
  --description "Allow Union data plane nodes access to OCIR" \
  --statements \
  '["Allow dynamic-group union-dataplane-nodes to manage repos in compartment id '"${COMPARTMENT_ID}"'"]'
```

## Deploy configuration

When you [deploy the data plane](../deploy/_index), start from the base values file (there is no published OCI overlay) and set the OCI-specific keys below. The shared `global` keys (`UNION_CONTROL_PLANE_HOST`, `CLUSTER_NAME`, `ORG_NAME`) are covered in the deploy walkthrough.

```bash
curl -O https://raw.githubusercontent.com/unionai/helm-charts/main/charts/dataplane/values.yaml
```

On top of the base file, set these keys, including the Object Storage endpoint, which the base file leaves empty:

- Set `storage.bucketName` and `storage.fastRegistrationBucketName` to your Object Storage bucket name(s).
- Set `storage.region` to your OCI region.
- Set `storage.endpoint` to your Object Storage S3 Compatibility API endpoint, `https://<TENANCY_NAMESPACE>.compat.objectstorage.<REGION>.oraclecloud.com`. Keep `storage.provider` at its default, `compat`.
- Set `storage.accessKey` and `storage.secretKey` to your customer secret key's access key and secret key. To keep them out of the values file, reference a Kubernetes Secret with `storage.credentialsSecretRef`, as on [Generic Kubernetes](./generic#deploy-configuration).

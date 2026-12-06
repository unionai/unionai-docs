---
title: Provision your AWS resources
description: Create the EKS cluster, S3 bucket, ECR repository and IAM roles that an AWS cluster pool needs.
icon: amazon
weight: 1
variants: -flyte +union
---

# Provision your AWS resources

Union.ai installs the data plane into your cluster for you, but the AWS resources it runs on must exist first. This page creates them with the AWS CLI and `eksctl`:

- an EKS cluster in Auto Mode, which adds and removes nodes as the data plane needs them
- one S3 bucket, the cluster pool's object store
- a private ECR repository
- separate system and task IAM roles for service accounts (IRSA)

At the end you have the values you enter when you [connect your cluster](../connect-a-cluster): four for the cluster pool, and two IAM role ARNs for registering the cluster.

> [!NOTE] Already have these resources?
> This page is optional. You can use an existing EKS cluster, S3 bucket, ECR repository and IAM roles instead, as long as they meet the same requirements:
>
> - The EKS cluster has an IAM OIDC provider, can add nodes as the data plane needs them (Auto Mode or a cluster autoscaler), and has no Metrics Server of its own, because the data plane chart installs one ([step 2](#2-create-the-eks-cluster)).
> - The S3 bucket blocks public access and has the CORS rule from [step 3](#3-create-the-s3-bucket).
> - The ECR repository is private, with the repository policy from [step 7](#7-grant-repository-access).
> - The two IAM roles have the trust policies from [step 5](#5-create-the-system-and-task-irsa-roles) and the permissions from [step 6](#6-grant-s3-and-secrets-manager-access).
>
> Then collect the values listed in [step 8](#8-collect-the-values-for-connecting-your-cluster), and go on to [Connect your cluster](../connect-a-cluster).

> [!NOTE] Not the manual setup
> These resources differ from the ones in the [legacy steps](./legacy), which installs the data plane with Helm: AWS Secrets Manager holds runtime secrets, IAM trust follows the namespace the agent chooses, and the data plane chart installs Metrics Server itself. Use this page only for a cluster you connect from the Union.ai UI.

## Agent-assisted provisioning

If you work with a coding agent, the `union-self-serve` skill from [union-skills](https://github.com/unionai-oss/union-skills/) can run this page for you. It creates the same resources as the steps below, but in a different order. It creates the S3 bucket and ECR repository (steps 3 and 4) first, so you can fill in the cluster pool form while the EKS cluster (step 2) builds. Then it runs steps 5–7. Some of its commands differ from the page's, such as its default Kubernetes version. It also carries the exported values from one step to the next, pauses for your approval before each command that creates a billable AWS resource, and tells you which values to plug into the Union.ai UI and which to copy back out of it.

Install the skills into your agent. Without `--target`, the installer detects the harnesses on your machine; pass `--target` to pick one explicitly.

{{< tabs "union-skills-install" >}}
{{< tab "Auto-detect" >}}
{{< markdown >}}

```shell
uvx union-skills install
```

Installs into every harness found on your machine.

{{< /markdown >}}
{{< /tab >}}
{{< tab "agents" >}}
{{< markdown >}}

```shell
uvx union-skills install --target agents
```

Installs into `~/.agents/skills/`, the cross-harness convention. Read by Codex and anything else that follows it. For a user-level Hermes installation, use the `hermes` target.

{{< /markdown >}}
{{< /tab >}}
{{< tab "claude" >}}
{{< markdown >}}

```shell
uvx union-skills install --target claude
```

Installs into `~/.claude/skills/`, read by Claude Code.

{{< /markdown >}}
{{< /tab >}}
{{< tab "codex" >}}
{{< markdown >}}

```shell
uvx union-skills install --target codex
```

Installs into `~/.agents/skills/`, read by Codex. `codex` is an alias for `agents` — it is the same directory.

{{< /markdown >}}
{{< /tab >}}
{{< tab "hermes" >}}
{{< markdown >}}

```shell
uvx union-skills install --target hermes
```

Installs into `~/.hermes/skills/`, read by Hermes.

{{< /markdown >}}
{{< /tab >}}
{{< tab "opencode" >}}
{{< markdown >}}

```shell
uvx union-skills install --target opencode
```

Installs into `~/.config/opencode/skills/`, read by opencode.

{{< /markdown >}}
{{< /tab >}}
{{< tab "pi" >}}
{{< markdown >}}

```shell
uvx union-skills install --target pi
```

Installs into `~/.pi/agent/skills/`, read by pi.

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

Add `--project` to any of these except `pi` to install into the current repository instead of your home directory, and `--dry-run` to see what would change without writing anything. The `pi` target supports user-level installation only.

Then ask your coding agent: `Use the union-self-serve skill for {union-deployment-hostname}`.

Use the bare hostname, for example, `{org}.hosted.unionai.cloud`; omit the `https://` scheme and any trailing slash.

## Prerequisites

- AWS CLI authenticated to the target account.
- `eksctl` 0.195.0 or later, `kubectl`, `jq`, and `envsubst` installed locally.
- Permissions to create EKS, EC2/VPC, IAM, S3, ECR, and CloudWatch resources.
- A Union.ai organization. See [Create your account and organization](../../sign-up/create-organization).

The commands create billable resources, including an EKS control plane, the EC2 nodes Auto Mode launches, and networking. With the data plane installed and no tasks running, they cost about $400–450 per month at on-demand prices in us-east-2. See [What Union.ai installs in your cluster](../whats-installed) for what runs on them and the cost breakdown. Choose a dedicated test account when possible.

Run every step in the same shell session. Later steps use the variables that earlier steps export.

## 1. Set names and verify your AWS identity

Choose names that are unique in the AWS account. `BUCKET_PREFIX` must also be globally unique, because S3 bucket names are global. Do not use the sample values unchanged.

```shell
export AWS_REGION=us-east-2
export NAME_PREFIX=<my-team>
export CLUSTER_NAME=${NAME_PREFIX}-union-selfserve
export KUBERNETES_VERSION=1.35
export BUCKET_PREFIX=${NAME_PREFIX}-union-selfserve
export METADATA_BUCKET=${BUCKET_PREFIX}-metadata
export ECR_REPO_NAME=${CLUSTER_NAME}
export SYSTEM_ROLE_NAME=${CLUSTER_NAME}-system
export TASK_ROLE_NAME=${CLUSTER_NAME}-task

# "*" supports the agent-selected release namespace. Replace it with a known
# namespace only after the cluster is connected and the chart release namespace
# is stable.
export DATAPLANE_NAMESPACE='*'

export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws sts get-caller-identity
```

Use a Kubernetes version that EKS currently supports in your region. If AWS no longer offers `1.35`, update `KUBERNETES_VERSION`.

## 2. Create the EKS cluster

Create the cluster in [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html). Auto Mode launches nodes when pods need them and removes them when they are idle, so the cluster grows to fit the data plane without a node group to size or an autoscaler to install. The configuration also turns off the default add-ons, so the EKS Metrics Server add-on is not installed: the data plane chart installs Metrics Server itself, and Auto Mode provides networking and DNS.

```shell
eksctl create cluster --config-file <(
  jq -n \
    --arg clusterName "${CLUSTER_NAME}" \
    --arg region "${AWS_REGION}" \
    --arg version "${KUBERNETES_VERSION}" \
    '{
      apiVersion: "eksctl.io/v1alpha5",
      kind: "ClusterConfig",
      metadata: {
        name: $clusterName,
        region: $region,
        version: $version
      },
      autoModeConfig: {
        enabled: true,
        nodePools: ["general-purpose", "system"]
      },
      addonsConfig: {
        disableDefaultAddons: true
      }
    }'
)
```

`eksctl` also creates the VPC and subnets the cluster uses, and the IAM role Auto Mode's nodes run as.

Associate an IAM OIDC provider, which both IRSA roles need, and look up the OIDC issuer and the Auto Mode node role. The first command is safe to run when the provider already exists.

```shell
eksctl utils associate-iam-oidc-provider \
  --cluster "${CLUSTER_NAME}" \
  --region "${AWS_REGION}" \
  --approve

export OIDC_PROVIDER=$(aws eks describe-cluster \
  --region "${AWS_REGION}" \
  --name "${CLUSTER_NAME}" \
  --query 'cluster.identity.oidc.issuer' \
  --output text | sed 's|https://||')

if [[ -z "${OIDC_PROVIDER}" || "${OIDC_PROVIDER}" == "None" ]]; then
  echo "Unable to resolve the cluster OIDC provider" >&2
fi

export NODE_ROLE_ARN=$(aws eks describe-cluster \
  --region "${AWS_REGION}" \
  --name "${CLUSTER_NAME}" \
  --query 'cluster.computeConfig.nodeRoleArn' \
  --output text)

if [[ -z "${NODE_ROLE_ARN}" || "${NODE_ROLE_ARN}" == "None" ]]; then
  echo "Unable to resolve the Auto Mode node role" >&2
fi
```

If either check prints an error, stop and fix it before you continue. Later steps put these values into IAM policies.

Configure access and check that the cluster is usable. If the identity that created the cluster is not an EKS administrator, grant its IAM role the EKS cluster-admin access policy before you run `update-kubeconfig`.

```shell
aws eks update-kubeconfig --region "${AWS_REGION}" --name "${CLUSTER_NAME}"
kubectl get namespaces
```

Confirm that `kubectl get namespaces` lists `kube-system` and the other default namespaces. `kubectl get nodes` may show few or no nodes at this point: Auto Mode starts them once there are pods to run. Then check that the cluster has no Metrics Server of its own, which would conflict with the one the data plane chart installs:

```shell
if kubectl get clusterrole system:metrics-server-aggregated-reader >/dev/null 2>&1; then
  echo "ERROR: An existing Metrics Server will conflict with the dataplane chart." >&2
else
  echo "No Metrics Server ownership collision detected."
fi
```

Do not install the EKS Metrics Server add-on on this cluster later. The data plane chart owns Metrics Server.

## 3. Create the S3 bucket

The bucket stores workflow metadata, task inputs and outputs, artifacts, and fast-registration code bundles. It is the object store you enter in the cluster-pool form. Union.ai configures the data plane to use it for both metadata and fast registration, so you do not need a separate fast-registration bucket.

For `us-east-1`, omit `--create-bucket-configuration`.

```shell
aws s3api create-bucket \
  --bucket "${METADATA_BUCKET}" \
  --region "${AWS_REGION}" \
  --create-bucket-configuration "LocationConstraint=${AWS_REGION}"

aws s3api put-public-access-block --bucket "${METADATA_BUCKET}" \
  --public-access-block-configuration \
  'BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true'
```

Add a CORS policy to the bucket, so the Union.ai UI can download code and artifacts through presigned URLs. If your UI is not served from a Union.ai domain, add its hostname to `AllowedOrigins`.

```shell
aws s3api put-bucket-cors \
  --bucket "${METADATA_BUCKET}" \
  --cors-configuration '{
    "CORSRules": [
      {
        "AllowedHeaders": ["*"],
        "AllowedMethods": ["GET", "PUT", "POST", "DELETE", "HEAD"],
        "AllowedOrigins": ["https://*.unionai.cloud", "https://*.union.ai"],
        "ExposeHeaders": ["ETag"],
        "MaxAgeSeconds": 3600
      }
    ]
  }'
```

For production, add an S3 lifecycle policy, the encryption and KMS controls your organization requires, and recovery retention appropriate for workflow data.

## 4. Create the private ECR repository

```shell
aws ecr create-repository \
  --repository-name "${ECR_REPO_NAME}" \
  --region "${AWS_REGION}" \
  --image-scanning-configuration scanOnPush=true

export IMAGE_REGISTRY=$(aws ecr describe-repositories \
  --repository-names "${ECR_REPO_NAME}" \
  --region "${AWS_REGION}" \
  --query 'repositories[0].repositoryUri' \
  --output text)
```

## 5. Create the system and task IRSA roles

The system role is assumed by the `union-system` and legacy `flytepropeller-system` service accounts in the data plane namespace. The task role is assumed by task-pod service accounts (`default` or `union`) in dynamic project namespaces.

Each command fills the shell variables into the trust policy with `envsubst`, creates the role, and records its ARN:

```shell
export SYSTEM_IAM_ROLE_ARN=$(aws iam create-role \
  --role-name "${SYSTEM_ROLE_NAME}" \
  --assume-role-policy-document "$(envsubst <<< '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::$AWS_ACCOUNT_ID:oidc-provider/$OIDC_PROVIDER"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "$OIDC_PROVIDER:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "$OIDC_PROVIDER:sub": [
            "system:serviceaccount:$DATAPLANE_NAMESPACE:union-system",
            "system:serviceaccount:$DATAPLANE_NAMESPACE:flytepropeller-system"
          ]
        }
      }
    }]
  }')" \
  --query 'Role.Arn' \
  --output text)

export TASK_IAM_ROLE_ARN=$(aws iam create-role \
  --role-name "${TASK_ROLE_NAME}" \
  --assume-role-policy-document "$(envsubst <<< '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::$AWS_ACCOUNT_ID:oidc-provider/$OIDC_PROVIDER"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "$OIDC_PROVIDER:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "$OIDC_PROVIDER:sub": [
            "system:serviceaccount:*:default",
            "system:serviceaccount:*:union"
          ]
        }
      }
    }]
  }')" \
  --query 'Role.Arn' \
  --output text)
```

## 6. Grant S3 and Secrets Manager access

Attach an inline policy to each role:

- The system role's policy gives the data plane services access to the bucket, and permits the Secrets Manager operations the operator proxy uses to create, describe, update, list and delete runtime secrets.
- The task role's policy lets task pods use the bucket, read runtime secrets, and obtain an ECR authorization token.

```shell
aws iam put-role-policy \
  --role-name "${SYSTEM_ROLE_NAME}" \
  --policy-name union-system-access \
  --policy-document "$(envsubst <<< '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "UnionDataBuckets",
        "Effect": "Allow",
        "Action": [
          "s3:DeleteObject*",
          "s3:GetObject*",
          "s3:ListBucket",
          "s3:PutObject*"
        ],
        "Resource": [
          "arn:aws:s3:::$METADATA_BUCKET",
          "arn:aws:s3:::$METADATA_BUCKET/*"
        ]
      },
      {
        "Sid": "SecretsManagerReadWrite",
        "Effect": "Allow",
        "Action": [
          "secretsmanager:CreateSecret",
          "secretsmanager:DeleteSecret",
          "secretsmanager:DescribeSecret",
          "secretsmanager:GetSecretValue",
          "secretsmanager:PutSecretValue",
          "secretsmanager:UpdateSecret",
          "secretsmanager:TagResource"
        ],
        "Resource": "arn:aws:secretsmanager:$AWS_REGION:$AWS_ACCOUNT_ID:secret:*"
      },
      {
        "Sid": "SecretsManagerList",
        "Effect": "Allow",
        "Action": "secretsmanager:ListSecrets",
        "Resource": "*"
      }
    ]
  }')"

aws iam put-role-policy \
  --role-name "${TASK_ROLE_NAME}" \
  --policy-name union-task-access \
  --policy-document "$(envsubst <<< '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "UnionDataBuckets",
        "Effect": "Allow",
        "Action": [
          "s3:DeleteObject*",
          "s3:GetObject*",
          "s3:ListBucket",
          "s3:PutObject*"
        ],
        "Resource": [
          "arn:aws:s3:::$METADATA_BUCKET",
          "arn:aws:s3:::$METADATA_BUCKET/*"
        ]
      },
      {
        "Sid": "SecretsManagerRead",
        "Effect": "Allow",
        "Action": [
          "secretsmanager:DescribeSecret",
          "secretsmanager:GetSecretValue"
        ],
        "Resource": "arn:aws:secretsmanager:$AWS_REGION:$AWS_ACCOUNT_ID:secret:*"
      },
      {
        "Sid": "ECRTokenPermission",
        "Effect": "Allow",
        "Action": "ecr:GetAuthorizationToken",
        "Resource": "*"
      }
    ]
  }')"
```

## 7. Grant repository access

Set a repository policy on the ECR repository. It gives the task role push and pull access, and gives the system role and the EKS node role pull access.

```shell
aws ecr set-repository-policy \
  --repository-name "${ECR_REPO_NAME}" \
  --region "${AWS_REGION}" \
  --policy-text "$(envsubst <<< '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "TaskPushPull",
        "Effect": "Allow",
        "Principal": {
          "AWS": "$TASK_IAM_ROLE_ARN"
        },
        "Action": [
          "ecr:BatchCheckLayerAvailability",
          "ecr:BatchGetImage",
          "ecr:CompleteLayerUpload",
          "ecr:DescribeImages",
          "ecr:DescribeRepositories",
          "ecr:GetDownloadUrlForLayer",
          "ecr:InitiateLayerUpload",
          "ecr:ListImages",
          "ecr:PutImage",
          "ecr:UploadLayerPart"
        ]
      },
      {
        "Sid": "SystemAndNodePull",
        "Effect": "Allow",
        "Principal": {
          "AWS": [
            "$SYSTEM_IAM_ROLE_ARN",
            "$NODE_ROLE_ARN"
          ]
        },
        "Action": [
          "ecr:BatchCheckLayerAvailability",
          "ecr:BatchGetImage",
          "ecr:DescribeImages",
          "ecr:DescribeRepositories",
          "ecr:GetDownloadUrlForLayer",
          "ecr:ListImages"
        ]
      }
    ]
  }')"
```

## 8. Collect the values for connecting your cluster

Print the values you will enter in the Union.ai UI, labelled with the fields they go in:

```shell
printf '%s\n' \
  "Cluster pool form:" \
  "  S3 Bucket          = s3://${METADATA_BUCKET}" \
  "  Account ID         = ${AWS_ACCOUNT_ID}" \
  "  Region             = ${AWS_REGION}" \
  "  Image registry     = ${IMAGE_REGISTRY}" \
  "Register cluster dialog:" \
  "  System IAM Role ARN = ${SYSTEM_IAM_ROLE_ARN}" \
  "  Task IAM Role ARN   = ${TASK_IAM_ROLE_ARN}" \
  "kubeconfig command: aws eks update-kubeconfig --region ${AWS_REGION} --name ${CLUSTER_NAME}"
```

Keep this output, and keep the shell where `kubectl` can reach the cluster: you run the agent install from it.

## Important behavior and cleanup

- The wide service-account trust is deliberate, for the agent-selected release namespace and dynamic task namespaces. Restrict `DATAPLANE_NAMESPACE` only when the actual release namespace is known and fixed.
- The pool uses one bucket for both metadata and fast registration. Do not create or configure a separate fast-registration bucket.
- The data plane chart owns Metrics Server. Do not add the EKS Metrics Server add-on to this cluster.
- This guide does not configure automatic expiry. Add S3 and ECR lifecycle rules before production use.
- To remove the environment, delete the cluster with `eksctl delete cluster`, then empty and delete the S3 bucket, delete the ECR repository, and delete the two IAM roles and their inline policies. Review every target before deletion.

## Next steps

**[Connect your cluster](../connect-a-cluster).** Create an AWS cluster pool with the values above, register the cluster, and install the agent.

{{< subpage-cards >}}

---
title: Create your account and organization
description: Sign up with your Google or Microsoft work account and create the organization that is your Union.ai workspace.
icon: person-plus
weight: 2
variants: -flyte +union
---

# Create your account and organization

Here you create your account and an organization. Your organization is your workspace in Union.ai. It holds your projects, workflows, resources and team members, and everything you do afterward happens inside it.

Once it exists, you can [run a workflow on your own machine](./run-locally) and follow it in the Union.ai UI, so you can see how Union.ai works before connecting any infrastructure.

## What you'll need

A Google or Microsoft account for work. Union.ai sign-up is currently only available through these identity providers.

## Create your account

Go to the **Sign up** page at [signup.hosted.unionai.cloud/signup](https://signup.hosted.unionai.cloud/signup) and select **Continue with Google** or **Continue with Microsoft**. Choose the account you want to use for Union.ai.

After you sign in, Union.ai looks up the organizations your company already has. If it finds any, or your browser remembers the organization you used last, Union.ai lists them: select **Create new organization**. If there are none, or you came from AWS Marketplace, you go straight to the [organization form](#create-your-organization).

> [!NOTE] Paying through AWS Marketplace?
> If you want the charges on your AWS bill, select **AWS Marketplace** on the sign-up page and [subscribe there](./aws-marketplace) first; you return to this step after you complete the subscription. That works wherever your cluster runs: how you pay is separate from where your data plane lives. Otherwise, sign up directly. Either way, your organization starts with a 30-day [Team trial](./team-trial).

## Create your organization

The organization is the top-level workspace in Union.ai. It is where your projects, workflows, resources, and team members live.

1. **Organization name.** This becomes your organization's web address, so it must be unique across Union.ai, and it cannot be changed later. Use lowercase letters, digits, and hyphens. As you type, Union.ai checks whether the name is available.

   ![The organization form with a name typed and shown as available, and the us-east-2 region selected](../../_static/images/deployment/marketplace/sign-up/create-org.png)

2. **Preferred Union region.** This is where your control plane runs. The control plane is the Union.ai service that manages your workflows, metadata, and user interface. You should choose the region closest to where you plan to install your data plane.

3. Select **Create organization**. Above the button, the form notes that by creating an organization you agree to Union.ai's Terms of Use and Privacy Policy, which open in a new tab. If you came from AWS Marketplace, the form doesn't show this notice.

Union.ai sets up your organization in about thirty seconds. You'll see each step complete: receiving the request, creating the organization, setting up sign-in, preparing your workspace, and finalizing.

![Union setting up the organization, showing the five setup phases](../../_static/images/deployment/marketplace/sign-up/setting-up-org.png)

## Open your organization

When setup finishes, Union.ai takes you to your organization's home page. Your organization's address is in your browser's address bar. Its form depends on the region you chose: `<your-org>.hosted.unionai.cloud` for `us-east-2`, and `<your-org>.<region>.unionai.cloud` for the other regions (for example, `<your-org>.eu-west-2.unionai.cloud`). You'll need it when you [set up the CLI](./run-locally#set-up-the-cli).

## Log in later

To return to an organization, go to the **Log in** page at [signup.hosted.unionai.cloud/login](https://signup.hosted.unionai.cloud/login) and select **Continue with Google** or **Continue with Microsoft**. Union.ai lists your company's organizations. Choose one, or select **Create new organization**. If your browser remembers the organization you used last, it appears first as **Continue to** your organization, marked **Last used**. Union.ai doesn't pick an organization for you, even when there is only one. Each organization controls its own access, so you can open only those you are a member of.

## Choose how to start

The home page offers two ways to start: **Run something locally** and **Connect your cluster**.

![The Union.ai home page, offering Connect your cluster and Run something locally](../../_static/images/deployment/marketplace/sign-up/connect-or-run.png)

The local route works straight away, and you can connect a cluster at any time.

## Next steps

- **[Run your first workflow locally](./run-locally).** Run a workflow on your own machine and follow it in the Union.ai UI, with no cluster. It covers the same steps as the in-app guide behind **Show me how** on the **Run something locally** card.
- **Or go straight to your own infrastructure.** Provision your cloud resources on [AWS](../selfmanaged/aws/_index), [GCP](../selfmanaged/gcp/_index), or [Azure](../selfmanaged/azure/_index), which is optional if you already have resources that meet the requirements, then [connect your cluster](../selfmanaged/connect-a-cluster).

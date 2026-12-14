---
title: License key
description: Get a license key for a Self-Hosted Base installation, add it, and set the limits it carries.
icon: key
weight: 4
variants: -flyte +union
---

# License key

A license key is what lets an installation make changes. Without a valid key, Self-Hosted Base is read-only: reads work, changes are refused, and runs in flight finish. Each installation needs its own key, issued for its 32-character install ID, which Self-Hosted Base generates on first start and keeps across upgrades.

## Get a key

1. In the Self-Hosted Base UI, open **Settings → License** and select **Get a key**. It opens Union.ai's sign-up with this installation's ID.
2. Sign in to your Union.ai organization, or sign up and create one. You land on the organization's **License Keys** page with this installation filled in. An administrator of your Union.ai organization issues the key there. Without a contract, it's a 30-day trial; an organization has one trial period, shared by all its installations. With a contract, the key lasts until the contract ends.
3. Back in the Self-Hosted Base UI, select **Add key** and paste it. With [authorization](./authorization) on, adding a key needs the installation's `admin` role. Read-only lifts right away.

You can also mount a key from a Secret:

```shell
kubectl -n union create secret generic selfhosted-base-license --from-literal=license-key=<key>
helm upgrade selfhosted-base unionai/selfhosted-base -n union -f values.yaml \
  --set license.existingSecret=selfhosted-base-license
```

Self-Hosted Base picks up a rotated key in the Secret without a restart. Keys are verified offline, against Union.ai's public keys built into each release; nothing is sent to Union.ai. Only keys Union.ai issues are accepted.

To send **Get a key** to your own license-request page instead, set `license.issueURL`. Keys still have to come from Union.ai.

## Organization

The UI greets the organization your key was issued to. The installation also has an organization of its own, which everything it stores and every SDK and CLI configuration uses: `onebox` unless you set it. To make the two match, set it on the first install, with `flyte install selfhosted-base --organization <your-organization>` or the chart's `organization` value. Keep it unchanged afterwards: the installation's data is stored under it. Requires Self-Hosted Base 2026.11.15 and `flyteplugins-union` 0.26.2 or later.

## Limits and entitlements

A key records your organization's limits and features when it is issued, such as the maximum number of users or concurrent runs. Self-Hosted Base holds the installation to them. They can't be changed inside Self-Hosted Base: when your organization's limits change, issue the key again and add the new one.

By default, a request over a limit is logged and counted, not refused. To refuse it, set the limit's mode through the chart's `extraConfig`:

```yaml
extraConfig:
  quotaEnforcement:
    limits:
      max_users: enforce
```

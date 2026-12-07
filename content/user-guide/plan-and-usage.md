---
title: Plan and usage
description: See your organization's plan, its limits, and how close your work has come to each limit.
icon: pie-chart
weight: 11
variants: -flyte +union
---

# Plan and usage

The **Plan & usage** page shows your organization's plan, the limits that come with it, and what you use against each limit.

To open it, go to **Settings** and select **Plan & usage** under **Billing**. Every member of the organization can open the page. The plan's price is shown only to members who can view billing.

> [!NOTE]
> If **Plan & usage** isn't listed under **Billing**, the page isn't turned on for your organization.

For the limits of each plan, see [Product tiers](../deployment/product-tiers).

## Plan

The top of the page names your plan, Team or Enterprise, how it is billed, and the date of your next invoice when it is known.

During a Team trial, this section shows the days and credit left in the trial instead. After a trial ends without an upgrade, it says that the organization is read-only until it upgrades to Team.

If your organization is over any limit right now, a **Limits exceeded for this organization** notice appears above the plan. It counts the seats and resources below and the runs and actions running now, not past peaks.

## Capacity

The **Capacity** section covers the limits that apply at every moment:

- **Concurrent runs** and **Concurrent actions**: the 30-day peak against the limit, and a bar for each day's peak over the last 30 days. Each day's peak is sampled every 5 minutes. Days that reached the limit are highlighted.
- **Actions per run**: your largest run by number of actions, with a link to the run and the day it started, against the limit.

Under each concurrency row, a line gives the day of the peak and how many runs or actions are running now. If the limit was reached, the line says on how many days instead. For concurrent actions, it also says how long new actions waited in the queue at the limit.

A day counts as at the concurrent-runs limit only when Union.ai's own run count reached the limit that day. A day it didn't count still shows its peak, but is never marked at the limit.

Select **Raise limits** to ask Union.ai for higher limits.

### Gotchas

- **Work on Union On-Demand is mostly left out.** The daily peaks mostly leave out work on Union On-Demand, and an organization that can run on Union On-Demand gets no running-now figure, even if it also has its own cluster. An organization that runs only on Union On-Demand sees its limits without daily bars.
- **A day with no data has no bar.** Days before your organization's capacity history starts are left empty, not shown as zero.
- **A figure that can't be read is left out.** Its row shows the limit alone.

## Seats and resources

The **Seats & resources** section shows what your organization has now against its limits: **Clusters**, **Members**, and **Active apps**.

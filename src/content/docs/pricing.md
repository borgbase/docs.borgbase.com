---
title: "Pricing and Invoicing"
description: "How BorgBase plans, base quota, flexible quota, and invoicing work."
sidebar:
  label: "Pricing"
---

[BorgBase](https://www.borgbase.com) pricing has two parts: a **base quota** included in your plan, and an optional **flexible quota** for extra or temporary storage needs. See the [front page](https://www.borgbase.com#pricing) for current plans and rates.

## 1. Base Quota

Start by choosing a plan that covers your regular backup needs. Your plan's base quota is paid upfront and covers all storage up to that limit across all repositories in your account.

## 2. Flexible Quota

On any paid plan, you can exceed your base quota by using the **flexible quota** — up to 3x the space included in your base plan — so temporary storage spikes or growing backups don't fail unexpectedly. You only pay for the extra storage you actually use above your base quota.

:::tip[Example]
Suppose you choose the Small plan, which includes a **250 GB** base quota and up to **750 GB** of flexible quota (**1 TB** total limit):

- Up to 250 GB: covered by your base plan at no extra cost.
- Between 250 GB and 1 TB: billed pay-as-you-go for the extra GB used each day.
:::

### How Flexible Quota Is Calculated and Billed

- **Calculated daily**: Additional storage usage above your base quota is measured once per day. You can check your daily usage and accrued total anytime under **[Account > Billing](https://www.borgbase.com/account?tab=billing)** (**Flexible Quota Usage**).
- **Billed on renewal or every two months**: Flexible quota charges are added to your invoice when you renew your plan. If your accrued balance becomes high enough before renewal, an interim invoice is generated on a two-month cycle instead.

## Changing Plans

If you regularly dip into your flexible quota or find that your current plan isn't the right fit, you can switch plans anytime under **[Account > Subscription](https://www.borgbase.com/account?tab=subscription)**. The new plan takes effect immediately and any unused time on your current plan is pro-rated.

## Custom Plans

If our standard plans are too small for your needs, we are happy to set up a custom plan. Send a short email to [hello@borgbase.com](mailto:hello@borgbase.com) with your estimated storage requirements.

## No Other Fees

You only pay for your base plan and any flexible storage you use. We don't charge for uploads, downloads, or API calls. **Please don't abuse this.** If we notice unusually high traffic, connections, or disk activity on your repository (for example, a cron job accidentally running every minute), we will contact you to help resolve it.

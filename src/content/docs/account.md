---
title: "Account and Support"
description: "Account security, data processing agreements, maintenance windows, account removal and how to get support."
sidebar:
  label: "Account and Support"
---

## How Do I Protect My Account With Two-Factor Authentication?

BorgBase supports two-factor authentication (2FA) with one-time passwords (OTP) from an authenticator app. Once enabled under **[Account > Settings](https://www.borgbase.com/account?tab=settings)** (**Enable 2FA**), logging in to the control panel requires the current code in addition to your password. This protects repository settings and SSH key assignments, even if your password is leaked. It doesn't affect backups, which authenticate with SSH keys or repository credentials.

## How Do I Get a Data Processing Agreement (DPA)?

If you store personal data with us, you can generate a GDPR Art. 28 data processing agreement yourself under **[Account > Billing](https://www.borgbase.com/account?tab=billing)** (**Data Processing Agreement**). This works on all plans, including the free plan.

1. Fill in your name or company and address under **Billing Details**. The DPA lists you as the data controller using these details.
2. Click **Generate DPA**, adjust the suggested processing details to match what you store with us and download the PDF.

No separate signature is needed. The data processing terms are part of our [terms of service](https://www.borgbase.com/tos), which you accepted when signing up. Our current sub-processors are listed on the [GDPR page](https://www.borgbase.com/gdpr).

## How Do I Fully Remove My Account?

If you have found another backup service and prefer to remove your account, you can do so at any time. Doing so removes your account data permanently. If you ever choose to start using BorgBase again, you will have to open a new account. If you ever had a paid subscription, we will still keep some invoicing data, as required by law. To remove your account:

1. Remove all your repositories and make sure the data is saved elsewhere. You can also download your whole repository via SFTP or `rclone`, as described in [Import and Export](/repositories/import).
2. Log in to your account and navigate to **[Account > Settings](https://www.borgbase.com/account?tab=settings)**. Then click **Remove Account**.

## Is There a Maintenance Window?

Sometimes it's necessary to restart services and servers to apply security and maintenance updates. Such updates are applied during off-peak hours, late morning and afternoon of that time zone. They are published on our [status page](https://status.borgbase.com/status/default).

## How Do I Get Support?

If you have any questions or issues regarding your BorgBase account, simply email [hello@borgbase.com](mailto:hello@borgbase.com) any time. You will generally receive a response within a few hours during working hours and within a day otherwise.

We are also happy to help out with questions around setting up backups using the various projects in the Borg ecosystem, for example Borgmatic, Vorta, and others on a best-effort basis. If you have a specific question, you will usually receive a speedy response. For more general questions (e.g. "How do I restore my backup?") or feedback on open source software, it's better to first read the related documentation, search the project's issue tracker, or – for genuine bugs – open an issue on GitHub. Here are some links for specific projects:

- **BorgBackup**: [Documentation](https://borgbackup.readthedocs.io/en/stable/index.html), [Issue Tracker](https://github.com/borgbackup/borg/issues/)
- **Borgmatic**: [Documentation](https://torsion.org/borgmatic/), [Issue Tracker](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/)
- **Vorta**: [Documentation](https://vorta.borgbase.com/), [Issue Tracker](https://github.com/borgbase/vorta/issues)

If you require additional support or integration, we can also connect you with a relevant maintainer or our parent company's [Quick Support offering](https://www.peakford.com/support/).

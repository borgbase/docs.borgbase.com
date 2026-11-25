---
title: "Repository Settings"
description: "Options available for each BorgBase repository: region, access keys, quota, monitoring alerts, SFTP access and compaction."
sidebar:
  label: "Settings"
---

Each repository has its own settings. You choose them when clicking **New Repository** on the [Repositories page](https://www.borgbase.com/repositories) and can change most of them later using the **Edit repository** icon in the repository's row. The same options are available via the [API](/api) using the `repoAdd` and `repoEdit` operations.

## Format and Region

- **Format**: The backup tool the repository is used with. See [Choose a Backup Tool](/setup) for a comparison. For Borg, you can also choose the Borg version per repository.
- **Region**: Where the repository is stored (US or EU). Storage servers use RAID-6 to protect against drive failures, but each repository lives in a single data center — it is not protected against a data center outage or fire. For geographic redundancy, back up to two repositories in different regions. See our [GDPR page](https://www.borgbase.com/gdpr) for our hosting providers.

## Access and SSH Keys

Borg repositories are accessed using SSH keys. Keys are first added to your account under **[SSH Keys](https://www.borgbase.com/ssh)** and then assigned to one or more repositories in the **Access** tab. A key that isn't assigned to a repository can't access it. See [SSH Keys](/setup/borg/ssh-keys) on how to create one.

Each key is assigned to a repository with one of two access levels:

- **Full access**: The key can add, prune, and delete archives and free up disk space.
- **Append-only access**: The key can add new archives, but data is never actually removed. Use this for the key kept on the machine being backed up, so a compromised machine can't destroy its own backups. See [Append-Only Mode](/repositories/append-only) for details.

It's good practice to use one key per machine. If a machine is lost or compromised, you can remove its key without affecting others.

Restic and Vykar repositories don't use SSH keys. Restic authenticates with the username and password included in the repository URL, and Vykar authenticates with an access token.

## Storage Quota

By default a repository can use all the storage available to your account. Optionally, you can limit the space a single repository may use under the **Advanced** tab. This is useful to keep one machine from using up the quota shared with others. See [Pricing](/pricing) on how storage use is billed.

## Monitoring Alerts

Under the **Monitoring** tab, BorgBase can alert you when a repository hasn't received a new backup for a set number of days. This catches the case where a backup job stops running silently, which a failure notification on the client would miss. Set the number of days to a bit more than your backup interval.

Alerts can be delivered by email, Pushover, or webhook (configured under **[Account > Alerts](https://www.borgbase.com/account?tab=alerts)**). For more ways to make sure backups are working, see our [verification checklist](/verify).

## SFTP Access

Under the **Advanced** tab, you can temporarily toggle **Enable SFTP access** to access the raw repository files. This is used to [import or export](/repositories/import) an existing repository. Switch SFTP access back off when done.

## Compaction

With Borg 1.2 and newer, pruned or deleted data only frees disk space once the repository is compacted. You can run this from the control panel using **More > Compact repository** in the repository's row, schedule it to run regularly on the server under the **Compaction** tab, or run `borg compact` with a full-access key. Server-side compaction is useful for repositories that are otherwise only accessed with append-only keys. See [How Can I Prune Append-Only Repositories?](/repositories/append-only#how-can-i-prune-append-only-repositories).

---
title: "Append-Only Mode and Storage Use"
description: "How append-only mode works on BorgBase for Borg, Restic and Vykar, when disk space is freed and why reported sizes can differ."
sidebar:
  label: "Append-Only and Storage Use"
---

Append-only mode, also called "delayed deletion", protects existing backups from being changed or removed by the client. You enable it per SSH key when [assigning keys to a repository](/repositories/settings#access-and-ssh-keys). In this mode, Borg will never remove old segments and instead adds a new transaction for any change in a transaction log. The result is that no data is ever deleted and operations (like archive prunes or deletions) can be undone. This is useful if the client machine shouldn't get full access to its own backups, for example to prevent an attacker from deleting backups after taking over a client machine. For full details and instructions on how to roll back, see the official [Borg docs](https://borgbackup.readthedocs.io/en/stable/usage/notes.html#append-only-mode).

:::note
Most of this page describes append-only mode as implemented in Borg 1.x. For Restic and Vykar, see [below](#how-does-append-only-mode-work-for-restic-and-vykar).
:::

## Why Can I Still Prune or Delete Archives With Active Append-Only Mode?

The server-side Borg process [doesn't know](https://github.com/borgbackup/borg/issues/3504#issuecomment-354765228) about the high-level commands (`borg delete`, `borg prune`) you run. It only knows about adding chunks, removing chunks, and so on. So with the current architecture, it's not possible to reject a `borg delete` command right away.

As a result, all high-level operations still work, but old data isn't deleted (delayed deletion). Effectively this means that while running backups with append-only SSH keys, no disk space will be recovered in your BorgBase repository with pruning. However, you can run a prune with a full-access SSH key when your free quota is running low, which will clear pruned backups and free up disk space.

With append-only mode enabled, the repository will have a timestamped transaction log. This [allows going back](https://borgbackup.readthedocs.io/en/stable/usage/notes.html#append-only-mode) to previous states, even if prune or delete commands were issued by the backup client.

If you need to restore an older repository version, you can use [SFTP mode](/repositories/import) to make the necessary edits or, preferably, download a backup copy of the whole repository before doing any edits.

## How Can I Prune Append-Only Repositories?

When using append-only mode, old transactions and segments are never cleaned from the repository and the size can grow over time. The timing and conditions of when old segments are cleaned up depend on the Borg version in use:

- **Borg 1.2.x and higher**: Use the `borg compact` command to *explicitly* clean up old segments at a suitable time. You can trigger this command from the BorgBase control panel under **More > Compact repository** in the repository table, schedule server-side compaction under the **Compaction** tab, or run `borg compact` directly with a full-access key.
- **Borg 1.1.x**: In this version, old segments are deleted *implicitly* when a write operation (e.g. `borg create`, `borg delete`) is done with a full-access key.

## How Does Append-Only Mode Work for Restic and Vykar?

Restic and Vykar repositories have a single set of credentials, so there are no separate append-only and full-access keys. Instead, append-only mode is a setting for the whole repository. Turn on **Enable append-only mode** in the **Access** tab when adding or editing the repository.

While it is on, the server rejects any request that deletes or changes existing data. Unlike Borg, this isn't a delayed deletion. For Restic, `restic forget` and `restic prune` fail with an error.

To remove old snapshots and free up space:

1. Pause backups from machines you don't fully trust.
2. Turn off append-only mode in the BorgBase control panel.
3. Run the cleanup from a trusted machine, for example `restic forget --keep-daily 7 --prune`.
4. Turn append-only mode back on.

There is no server-side compaction for Restic repositories, so pruning is always done from the client.

## Why Is BorgBase Showing the Same Storage Use After Deleting or Pruning Archives?

There are situations where removing an archive doesn't automatically delete the data associated with it. This can have multiple reasons:

- The same data segment is still associated with another archive. For example, if you have two archives referencing the same files and you delete one of them, the data usage will stay the same.
- You are using an append-only key. In this case the server-side Borg process ignores all requests to actually delete any data and transactions can be rolled back. See [above](#why-can-i-still-prune-or-delete-archives-with-active-append-only-mode) for more.
- When using Borg `1.2.x` or higher, old data is only deleted when running `borg compact` or running **More > Compact repository** from the BorgBase control panel. Before that, no disk space is released.
- When using Borg `1.1.x`, old data is cleaned up only during a *write operation* to the repository. So if you changed key permissions recently, there can be a delay before the data is cleaned up.

## Why Is the Repository Size Shown in the Web Interface Different From `borg info`?

BorgBase always displays the actual disk usage as measured on the file system. This includes some metadata and index files, so slight variations from the space usage reported via `borg info` under *All archives > Deduplicated size* are expected.

If you see larger variations, you are probably running your repository in *append-only mode*. This means `borg` never really deletes old segments, so the actual disk usage will be higher than what `borg` reports over time. From the [Borg docs](https://borgbackup.readthedocs.io/en/stable/usage/notes.html#append-only-mode):

> As data is only appended, and nothing removed, commands like prune or delete won’t free disk space, they merely tag data as deleted in a new transaction.

If you are OK with fully removing those old segments, you can run `borg compact` (starting with Borg 1.2) or perform any write operation with a full-access key (earlier Borg versions). This will free the space, and the actual usage and the usage calculated by Borg will match more closely.

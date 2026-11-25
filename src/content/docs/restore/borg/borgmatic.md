---
title: "Restoring Files With Borgmatic"
description: "List archives and restore files from a Borg repository using Borgmatic."
sidebar:
  label: "Restore with Borgmatic"
---

_Reviewed in November 2026_

If you already use Borgmatic for your backups, it may be easier to use Borgmatic syntax for restoring.

:::note
You should be comfortable using the command line. If you prefer a graphical client, see [restoring with Vorta](https://vorta.borgbase.com/usage/restore/) instead. These instructions work on macOS and popular Linux distributions like Debian, Ubuntu, Red Hat, Fedora, and CentOS.
:::

## Prerequisites

You should already have Borg and Borgmatic installed and know how to use the command line. If you haven't installed Borg yet, have a look at [the command line setup guide](/setup/borg/cli). Refer to the official [Borgmatic documentation](https://torsion.org/borgmatic/how-to/set-up-backups/) for setting up Borgmatic. If your repository is hosted on BorgBase, your config file can be automatically generated using the **[Setup Wizard](https://www.borgbase.com/setup)**.

Borgmatic automatically uses the repository and passphrase defined in the config file, so they don't need to be specified again.

## Step 1 – Listing Archives and Files

Assuming that you have Borgmatic configured and making backups, first find the right archive (often called a snapshot or version) to restore by listing them:

```bash
borgmatic repo-list
```

After choosing the right archive, you can view files contained in it. With Borg 2, archives of a series share the same name, so pass the archive ID shown in the first column or `latest` to `--archive` instead:

```bash
borgmatic list --archive server-2020-04-01
```

Or look only at files in a specific archive and folder:

```bash
borgmatic list \
    --archive server-2020-04-01 \
    --path var/www/example.com
```

## Step 2 – Extracting Files

Make sure you are in the directory you would like to restore to, as Borgmatic extracts the files into the current working directory.

If you would only like to restore a particular directory from a backup, it's as easy as adding `--path` with the directory or file you would like to restore (minus the leading `/`). To extract into a folder other than the current one, add `--destination $SOME_FOLDER` (the folder must already exist).

For example, if you would like to restore only `/mnt/catpics` from the same archive, the full command is:

```bash
borgmatic extract \
    --archive server-2020-04-01 \
    --path mnt/catpics \
    --destination /mnt/new-directory
```

This restores the full path of that particular directory, but only includes that directory.

## Conclusion

If you already keep your Borg settings in Borgmatic, you should also use it to extract backups. For more details, see [the official Borgmatic documentation](https://torsion.org/borgmatic/how-to/extract-a-backup/).

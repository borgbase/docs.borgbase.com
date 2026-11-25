---
title: "Restoring Files by Mounting and Browsing a Borg Archive"
description: "Mount a Borg repository with FUSE to browse archives and restore individual files."
sidebar:
  label: "Mount and Browse Archives"
---

_Reviewed in November 2026_

:::note
You should be comfortable using the command line. If you prefer a graphical client, see [restoring with Vorta](https://vorta.borgbase.com/usage/restore/) instead. These instructions work on macOS and popular Linux distributions like Debian, Ubuntu, Red Hat, Fedora, and CentOS.
:::

:::note
The commands on this page use Borg 1.x syntax. Borg 2 takes the repository via `BORG_REPO` or `-r` and the archive as a separate argument, as described in the [setup tutorial](/setup/borg/cli).
:::

## Goals

This article assumes that you have set up a backup workflow to a local or remote Borg repository and now want to restore files from it. Borg offers two different ways to restore files. The `borg mount` command allows you to browse multiple archives and find the exact file you are looking for. Due to overhead from the FUSE mount library, speed can be slower when restoring a large number of files — that is where [`borg extract`](/restore/borg/cli) comes in. If you already know which files you need, `borg extract` can quickly restore large quantities of data including all metadata.

## Prerequisites

You should already have Borg installed and know how to use the command line. If you haven't installed Borg yet, have a look at [the command line setup guide](/setup/borg/cli).

## Step 1 – Set Up FUSE

The FUSE library allows mounting arbitrary file systems in user space. It's available for all popular systems. The [official Borg docs](https://borgbackup.readthedocs.io/en/stable/installation.html) have a detailed overview for each system. You need two parts: the FUSE library itself and the Python wrapper for it.

**For macOS**: Install the FUSE library from Homebrew:

```bash
brew install --cask macfuse
```

**For Debian/Ubuntu**: The FUSE library is available from the main package repository:

```bash
sudo apt-get install libfuse3-dev fuse3 pkg-config
```

**For Red Hat/Fedora/CentOS**: FUSE is available from the official repository:

```bash
sudo dnf install fuse-devel fuse pkgconfig
```

## Step 2 – Install Borg With FUSE Support

FUSE support is an optional add-on for Borg. Install it like this:

```bash
pip3 install 'borgbackup[llfuse]'   # macOS, Red Hat/Fedora (FUSE 2)
pip3 install 'borgbackup[pyfuse3]'  # Debian/Ubuntu (FUSE 3)
```

On macOS, you can also use Borg's [FUSE-enabled Homebrew Tap](https://github.com/borgbackup/homebrew-tap).

## Step 3 – Validate Installation and Repository

Next, make sure everything is installed properly and you have access to the backup repository:

```bash
borg info ssh://w66xh7lj@w66xh7lj.repo.borgbase.com/./repo
```

You should see output similar to this. If you get an error, check that you have access to the repository. If your repository is encrypted, Borg will also ask for the passphrase or keyfile.

```text
Repository ID: daf2e2b94a1b57f0effc96939813ef58d0af04414f92f87c3e092a99adaa90eb
Location: ssh://w66xh7lj@w66xh7lj.repo.borgbase.com/./repo
Encrypted: Yes (repokey BLAKE2b)
Cache: /Users/manu/.cache/borg/daf2e2b94a1b57f0effc96939813ef58d0af04414f92f87c3e092a99adaa90eb
Security dir: /Users/manu/.config/borg/security/daf2e2b94a1b57f0effc96939813ef58d0af04414f92f87c3e092a99adaa90eb
------------------------------------------------------------------------------
                       Original size      Compressed size    Deduplicated size
All archives:              665.90 MB            577.88 MB             68.41 MB

                       Unique chunks         Total chunks
Chunk index:                    1359                 6711
```

If you installed Borg and `llfuse` via `pip`, you can also verify that the packages are installed:

```bash
pip freeze | grep llfuse
pip freeze | grep borgbackup
```

## Step 4 – Mount and Unmount the Backup

The `borg mount` command allows simple browsing and restoring of individual files without their complete metadata. This is great for restoring a few documents or images.

First create a new folder as a mount point. Since we're not working with root permissions, we won't use `/mnt` — any empty folder in your home directory will suffice:

```bash
mkdir borg-mount
```

Next, mount the whole repository into the newly created folder. This gives you a view of *all* archives in the repository:

```bash
borg mount ssh://w66xh7lj@w66xh7lj.repo.borgbase.com/./repo borg-mount
```

If there was no error, you should now see all your archives in the `borg-mount` folder:

```bash
ls -l borg-mount
```

Depending on the archive names used, the output will look similar to this:

```text
drwxr-xr-x  1 manu  staff  0 Feb 16 12:04 nyx2-test-repo-2019-02-16T12:04:06
drwxr-xr-x  1 manu  staff  0 Mar  5 13:12 nyx2-test-repo-2019-03-05T13:12:04
drwxr-xr-x  1 manu  staff  0 Mar 19 22:36 nyx2-test-repo-2019-03-19T22:36:07
drwxr-xr-x  1 manu  staff  0 Mar 25 23:29 nyx2-test-repo-2019-03-25T23:29:35
drwxr-xr-x  1 manu  staff  0 Mar 26 23:02 nyx2-test-repo-2019-03-26T23:01:57
drwxr-xr-x  1 manu  staff  0 Mar 27 09:21 nyx2-test-repo-2019-03-27T09:21:42
```

You can now browse this folder structure and copy the files you need. When you are done, unmount the repository so the lock is released:

```bash
borg umount borg-mount
```

For more information on mounting, check out [the official Borg documentation](https://borgbackup.readthedocs.io/en/stable/usage/mount.html).

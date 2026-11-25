---
title: "Setting Up Backups With Restic"
sidebar:
  label: "Restic"
description: "Initialize a Restic repository on BorgBase and take a first snapshot."
---

Restic sends backups to BorgBase over HTTPS and authenticates with a username and password, which are part of the repository URL. Before you start, [create a repository](/setup#next-steps) with the Restic format and copy its URL from the BorgBase control panel. It starts with `rest:https://`.

## Step 1 – Initialize Repository

First you need to initialize the repository. This sets up encryption and writes supporting files. To avoid passing the repository URL and password with each command, set them as shell variables:

```bash
export RESTIC_REPOSITORY=rest:https://xxxxx:yyyyyyyyyyy@xxxxx.repo.borgbase.com
export RESTIC_PASSWORD=mysecret
```

To initialize the repository:

```bash
restic init
```

## Step 2 – First Snapshot

Restic calls each backup run a "snapshot". It is the state of a specific folder at a specific time. To take a snapshot of folder `/var`:

```bash
restic backup /var
```

Verify that your snapshot is there:

```bash
restic snapshots
```

## Next Steps

- [Verify](/verify) that your backups are working.
- Try a [test restore](/restore/restic).

## Further Reading

You can find more on how to use Restic in the [official Restic documentation](https://restic.readthedocs.io/en/stable/010_introduction.html).

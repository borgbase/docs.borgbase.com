---
title: "Verify Existing Backups"
description: "A 5-point checklist to verify that your backups are running, complete, independent, and protected from modification."
sidebar:
  label: "Verify"
---

Untested backups are like Schrödinger's cat. Nobody knows they're dead or alive. This article helps to methodically evaluate the quality of a backup.

## TL;DR
You can evaluate the quality of a backup by considering these 5 points:

- [x] Backups are happening
- [x] Backups are happening often enough
- [x] Backups contain the expected data
- [x] Backups are independent (enough) from the source data
- [x] Backups are safe from modification

## Prerequisites

You should have a backup process in place and working. If you are still working on setting up your backups, then start with this [higher-level guide](/strategy) on backup strategy and then check back when it's all up and running.

## Checklist for Existing Backups
### 1. Backups Are Happening
This is the most common and easiest to spot. You want to have a way to be sure your backup script still works after months or years of updates and server modifications. So it's essential to log successful runs, the absence of successful runs, and failures. And keep in mind that the absence of failures isn't the same as success. If your script just doesn't run, it can't fail.

There are a few services that are specialized in monitoring cron jobs. They will also alert you about the absence of successful backups, not just failures. Borgmatic, a very useful wrapper around Borg, implements a number of them, as described [here](https://torsion.org/borgmatic/reference/configuration/monitoring/). Or you can ping a service endpoint at the end of a run like this:

```text
1 1 * * 0  backup.sh && curl http://my-monitor.com/success
```

For [Borgmatic](https://torsion.org/borgmatic/reference/configuration/command-hooks/) you can define command hooks that are called when failures happen:

```yaml
commands:
    - after: error
      run:
          - send-message.sh "Error with {repository}"
```

And log successful runs:

```yaml
healthchecks:
    ping_url: http://my-monitor.com/success
```

When using [BorgBase](https://www.borgbase.com/), we will also monitor for the absence of successful backups for you and alert you when they are absent for too long. See [Monitoring Alerts](/repositories/settings#monitoring-alerts).

### 2. Backups Are Happening Often Enough
This is less a technical problem, and more an organizational one. It's related to your recovery point objective (RPO), as described [here](/strategy#backup-frequency-mismatch). In a nutshell, RPO is a fancy way of saying that a backup becomes less useful, as it becomes older.

Always match your backup technique and interval to the speed at which data changes. For an office file server with daily backups, you risk losing a whole day's work. In this case you could add another backup run at noon or set up hourly local snapshots to cover the most common risks of accidental deletions.

### 3. Backups Contain the Expected Data
This error is hard to catch with automated tooling. So the best way is to browse or mount the backup and look at a few files and folders. You can use [Vorta](https://vorta.borgbase.com/), the desktop backup client BorgBase maintains to browse the actual files. Or mount an archive and browse it locally. For BorgBase you can also track the change in space usage over time on a chart. Though this may miss issues with small folders or data that doesn't change much.

Another way to *really* verify a backup, is to use it while migrating to a new server or do a [trial restore](/restore).

Borg can also verify the consistency of the repository itself with `borg check`. This reads a lot of data, so [run it once a month at most](/troubleshooting/performance#how-often-should-i-run-borg-check).

### 4. Backups Are Independent (Enough) From the Source Data
Backups are there to protect from uncertain events that may happen. If one event can take down your backup *and* the source data at the same time, it's not a good backup. Some examples:
- Your backup for your laptop is on a USB drive in your house. The house burns down, destroying the laptop and USB drive.
- Your backup is with a cloud provider that's managed and accessed by the same admin account managing the source data. So anyone breaking into this account could remove the source data *and* the backup.
- A hosting company is generous enough to include some free backup space with your hosting package. This is great but risks losing all your data if this one company goes out of business unexpectedly.

For more examples, see [Unwanted Correlations](/strategy#unwanted-correlations) in our strategy guide.

Of course, it will be difficult to fully uncorrelate your data from the backup. Hence the "enough" in the title. It will still be on the same planet and maybe the same country. But there are many ways to improve the situation by putting your eggs in different baskets, i.e. providers, regions, drives of the same company, etc.

### 5. Backups Are Safe From Modification
This final point applies to all "push" style backups where the source machine also initiates the backup. Popular sync solutions, like Dropbox, fall into this category: a file is changed locally and Dropbox uploads the file, potentially overwriting the remote backup copy. Another example would be simple (S)FTP storage space, where either only one copy of the data is kept or the client has permission to modify the data.

While Borg is also a push backup, you can enable [*append-only* mode](/repositories/append-only), which will preserve all data until the repository is explicitly cleaned up. To avoid backups growing too large, pair this with [server-side compaction](/repositories/append-only#how-can-i-prune-append-only-repositories).

## Conclusion
Now you know many ways in which a backup can go wrong and hopefully more ways to avoid ever getting in a bad backup situation.

This article was adapted from [5 Common Backup Failures and How to Avoid Them](https://noted.lol/common-backup-failures/), initially published on [Noted.lol](https://noted.lol/).

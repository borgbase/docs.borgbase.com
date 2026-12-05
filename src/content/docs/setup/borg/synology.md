---
title: "Set Up BorgBackup on Synology DiskStation"
description: "Install BorgBackup and Borgmatic on a Synology NAS and schedule offsite backups to BorgBase from DSM."
sidebar:
  label: "Synology NAS"
---

It's possible to install BorgBackup on a Synology NAS device and use it for offsite backups to [BorgBase](https://www.borgbase.com). The following steps don't require terminal access and set up a regular task in the DSM web interface.

:::note
An earlier version of this tutorial described a setup using only Borg. Since 2020, Borgmatic is included in the Synology Borg package, which makes setup much easier. To avoid using the command line, this tutorial puts the SSH key and Borgmatic config into a hidden share on the data directory. Alternatively, these files could also be kept under `/root/.config/borgmatic/config.yaml` and `/root/.ssh`.
:::

## Step 1 – Install BorgBackup and Borgmatic

[SynoCommunity](https://synocommunity.com) provides an updated Borg package for DSM. It also includes [Borgmatic](https://torsion.org/borgmatic/), which is a wrapper around Borg to manage configs, pruning, and repository checks.

To install it, follow the steps outlined on their [website](https://synocommunity.com/#easy-install) or below:

1. Log in to the DSM web interface.
2. Open **Package Center**.
3. Go to **Settings > Package Sources** and click **Add**.
4. Enter `SynoCommunity` as the name and `https://packages.synocommunity.com` as the location.

<img src="/img/synology/add-community-repo.png" alt="Adding SynoCommunity package source in Synology Package Center" width="800" />

You should now see a new **Community** entry on the left side that has **Borg** listed as a package. Click **Install** to install Borg together with Python 3.

## Step 2 – Create Hidden Shared Folder for Borg Config Files

Now, add a new hidden share to have easy access to Borg config files:

1. Open the DSM **Control Panel** and choose **Shared Folder**.
2. Click **Create**, enter a name and description, and choose to hide the folder. You also won't need the recycle bin.

<img src="/img/synology/add-shared-folder.png" alt="Creating a hidden shared folder in Synology DSM Control Panel" width="800" />

## Step 3 – Create SSH Keys

Next, create a new private key for the Synology NAS and place it in the folder. You can either create the key on the device itself by logging in via SSH (advanced option) or create it locally and copy it over:

```bash
ssh-keygen -t ecdsa -b 384 -f ./id_synology
```

You will end up with two files: the private key (`id_synology`) and the public key (`id_synology.pub`). Copy the private key to the new `BorgBackup` shared folder on the DSM and add the public key under **[SSH Keys](https://www.borgbase.com/ssh)** in your BorgBase account.

## Step 4 – Add Borgmatic Config

Next, add a Borgmatic config file in the shared folder created above. You can copy a template from the BorgBase control panel under **[Setup Wizard](https://www.borgbase.com/setup)** or from [Borgmatic's website](https://torsion.org/borgmatic/). A minimal example (`borgmatic.yml`):

```yaml
# List of source directories to back up.
source_directories:
    - /volume1/data
    - /volume1/more-data

# Paths of local or remote repositories to back up to.
repositories:
    - path: ssh://xxxxx@xxxxx.repo.borgbase.com/./repo

# Point to your private key.
ssh_command: ssh -i /path/to/private/key

# Add passphrase used during repo init.
encryption_passphrase: "my-secret-passphrase-8859849"

# Retention policy for how many backups to keep.
keep_daily: 7
keep_weekly: 4
keep_monthly: 6

# List of checks to run to validate your backups.
checks:
    - name: repository
      frequency: 4 weeks
```

See the [Borgmatic configuration reference](https://torsion.org/borgmatic/docs/reference/configuration/) for all available options. At a minimum, adjust:

- Folders to back up (`source_directories`)
- Path to private SSH key (`ssh_command`)
- BorgBase repository URL (`repositories`) — you can also list multiple repositories for geographic redundancy
- Encryption passphrase used during repository initialization (`encryption_passphrase`)

Save the contents of the file as e.g. `borgmatic.yml`.

## Step 5 – Add Backup Task

In this step we add a daily task to create a new Borg archive. This is done in the web interface, where you can choose daily, weekly, or monthly backup frequencies.

First return to the **Control Panel**, switch to **Advanced Mode** in the top-left, and open **Task Scheduler**.

Then click **Create > Scheduled Task > User-defined script**.

<img src="/img/synology/task-scheduler-1.png" alt="Creating a user-defined scheduled task in Synology Task Scheduler" width="800" />

In the next screen, enter any name for the task. The user should be `root` so it has full access to all files. The settings under **Schedule** can be adjusted to fit your needs.

Add the path of your Borgmatic binary and config file under **Task Settings**, e.g.:

```bash
/usr/local/bin/borgmatic -c /path/to/borgmatic.yml create prune compact
```

To regularly verify the integrity of your backups, add a monthly task for repository checking (please don't run daily checks, as they put heavy load on our servers):

```bash
/usr/local/bin/borgmatic -c /path/to/borgmatic.yml check
```

<img src="/img/synology/task-scheduler-2.png" alt="Entering the Borgmatic command in Synology Task Settings" width="800" />

:::note[Initialize Repository]
If you are using a brand new repository, initialize it first. This can be done via Borgmatic using the config you added above — run the command below either from the command line or as a one-off task under **Task Scheduler**:

```bash
/usr/local/bin/borgmatic -c /path/to/borgmatic.yml repo-create -e repokey-blake2
```
:::

That's it. Now you are ready to run the backup script. To trigger a manual test run, select the new task and click **Run**. You should see increased CPU usage and upload activity in the resource monitor widget. If there are any errors, you will find them in a log file in the shared folder.

## Conclusion

Now you have an efficient offsite backup of your essential data with everything integrated and logged in the web interface.

As always, if you have any additions or questions regarding this guide, feel free to open an issue or pull request in the [GitHub repo](https://github.com/borgbase/docs.borgbase.com) or email us at [hello@borgbase.com](mailto:hello@borgbase.com).

---
title: "How to Back Up Your Desktop Using Pika Backup"
description: "Pika Backup is a GTK program written in Rust designed to make simple backups based on Borg."
sidebar:
  label: "Pika Backup"
---

**[Pika Backup](https://apps.gnome.org/app/org.gnome.World.PikaBackup/)** is a GTK program designed to make simple backups based on Borg. Frequent rumors that this software's name is related to a monster with electrical abilities are unfounded.

<img src="/img/setup/home.jpg" alt="Pika Backup main screen" width="450" />

## Features

- Set up new backup repositories or use existing ones
- Create local or remote backups
- Save time and disk space because Pika Backup does not need to copy known data again
- Encrypt your backups
- List created archives and browse through their contents
- Recover files or folders via your file browser
- Supports automatic scheduled backups and clean up of old archives
- Source can be found [here](https://gitlab.gnome.org/World/pika-backup)

## Install

Pika Backup can be installed using one of these options:

- [Flathub](https://flathub.org/apps/details/org.gnome.World.PikaBackup): `flatpak install flathub org.gnome.World.PikaBackup`
- On Arch Linux through the [AUR package](https://aur.archlinux.org/packages/pika-backup)
- Built from [source](https://gitlab.gnome.org/World/pika-backup) using GNOME Builder

## Connect to Repository

- Create an SSH key locally and add it in the BorgBase control panel under **[SSH Keys](https://www.borgbase.com/ssh)** — see [SSH Keys](/setup/borg/ssh-keys) for details.
- Create a new repository under **[Repositories](https://www.borgbase.com/repositories) > New Repository**, and be sure to select the SSH key you created under the **Access** tab.

<img src="/img/setup/addNewRepo.png" alt="Add new repository in Pika Backup" width="450" />

- (Recommended) Choose to use encryption and add a passphrase in Pika Backup.
- Additional flags can be used via the advanced options box.
- Choose which files and folders to back up and which to exclude.

<img src="/img/setup/userHostSupportBeta.png" alt="Pika Backup setup screen" width="450" />

## Scheduled Backups

- Click the **Scheduled Backups** tab.
- Toggle **Regularly Create Backups**.
- Choose a frequency (Daily, Weekly, Monthly, etc.).
- There is an option to **Regularly Delete Old Archives**, which is useful if you have storage constraints.

<img src="/img/setup/backupScheduleBeta.png" alt="Schedule automatic backups in Pika Backup" width="450" />

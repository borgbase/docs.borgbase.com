---
title: "Setting Up Backups With Borg"
description: "Ways to set up Borg backups to BorgBase on desktops, servers and NAS devices."
sidebar:
  label: "Overview"
---

Borg is a lightweight backup client that you install locally to prepare your data before sending it to BorgBase for storage. Borg deduplicates, compresses, and encrypts your files before sending them to us. Depending on your environment, there are different ways to set up Borg:

- Our [Command Line Tutorial](/setup/borg/cli) describes general steps to set up Borg with Borgmatic and works on most systems.
- The community-maintained [Docker image](https://github.com/borgmatic-collective/docker-borgmatic) comes with all dependencies to run Borg and Borgmatic.

## Desktop

For macOS and Linux desktops we offer [Vorta](/setup/borg/vorta), our desktop client. It provides a graphical user interface around Borg and integrates with your desktop environment to make creating, browsing, and restoring backups easier.

If you are new to Vorta and BorgBackup, be sure to start with [this video](https://www.youtube.com/watch?v=asZX2YbTaNE) by Sun Knudsen. He gives a high-level overview of Borg's concepts and then walks through doing backups with Vorta step by step.

For GNOME desktops there is also the community-maintained [Pika Backup](/setup/borg/pika).

## Servers and NAS

- Our [Ansible role](/setup/borg/ansible) can be used to fully automate the setup process.
- If you run a NAS, see our [Synology](/setup/borg/synology) tutorial or this community-written [TrueNAS tutorial](https://runby.coffee/backing-up-truenas-with-borg/).
- The community-maintained [Borg UI](/setup/borg/borg-ui) is a web interface for Borg on servers and NAS. It runs as a container or natively and has a BorgBase preset for the repository path and SSH key setup.
- JVM Host offers a paid Borg plugin for use with DirectAdmin ([tutorial](https://www.jvmhost.com/articles/directadmin-borg-plugin/) and [order page](https://www.jvmhost.com/software.html)).
- If you run a database server like MySQL, MariaDB, or Postgres, see [Databases](/setup/borg/databases) on how to properly dump the data before a backup run.

## Import and Export Existing Repositories

If you have an existing Borg repository and would like to keep your existing archive history, you can also [import (and export) repositories using SFTP](/repositories/import).

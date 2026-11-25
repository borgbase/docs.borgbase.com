---
title: "Ansible"
description: "Use Ansible for automatically setting up clients and repositories."
---

We provide a ready-to-use Ansible role to install Borg, Borgmatic, and a cron job on a Linux client (tested on Ubuntu/Debian/CentOS/Fedora). Example usage in a playbook:

```yaml
- hosts: webservers
  roles:
    - role: borgbase.ansible_role_borgbackup
      borgbackup_config:
        encryption_passphrase: CHANGEME
        repositories:
          - ssh://m5vz9gp4@m5vz9gp4.repo.borgbase.com/./repo
        source_directories:
          - /srv/www
          - /var/lib/automysqlbackup
```

## Steps to Use This Role

1. Install via [Ansible Galaxy](https://galaxy.ansible.com/ui/standalone/roles/borgbase/ansible_role_borgbackup) or clone the [GitHub repository](https://github.com/borgbase/ansible-role-borgbackup) into your `roles` folder.
2. Add a new repository without an SSH key in [BorgBase](https://www.borgbase.com/repositories).
3. Replace the Borg passphrase, repository URL, and source directories in your playbook.
4. Run the playbook against the client host. A new SSH key will be created and displayed.
5. Add the new SSH key under **[SSH Keys](https://www.borgbase.com/ssh)** in BorgBase and assign it to your repository.
6. Run `sudo borgmatic repo-create --encryption repokey-blake2` on the client to validate the connection and initialize the new repository.

Learn more on the [GitHub page of the project](https://github.com/borgbase/ansible-role-borgbackup).

## Interacting With the BorgBase API via Ansible

[Andy Hawkins](https://github.com/adhawkins/) has created a range of Ansible modules that interact with the BorgBase API for a fully automated setup. They allow adding a repository or SSH key to BorgBase. Install the collection from [Ansible Galaxy](https://galaxy.ansible.com/adhawkins/borgbase):

```bash
ansible-galaxy collection install adhawkins.borgbase
```

For more details, see the [GitHub repo](https://github.com/adhawkins/ansible-borgbase) or the [module documentation](https://adhawkins.github.io/ansible-borgbase/collections/adhawkins/borgbase/index.html).

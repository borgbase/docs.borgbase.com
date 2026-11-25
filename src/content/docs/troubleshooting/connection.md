---
title: "Connection and SSH Issues"
description: "Fix refused connections, SSH key errors and dropped SSH sessions when backing up to BorgBase."
sidebar:
  label: "Connection Issues"
---

## All Connections to a BorgBase Repo Fail With an Error Immediately

If you get a `Connection refused` error, there may have been too many failed login attempts. Those could also be caused by retry scripts. In this case, your IP may be blocked for 20 minutes from this server. The solution is simply to wait a few minutes and ensure there aren't too many failed logins.

If you get `Permission denied (public key)`, `Connection closed by remote host. Is borg working on the server?`, or get asked for an SSH *password* (as opposed to a Borg *passphrase*), it is almost always a problem with SSH keys. Double-check the following to debug further:

1. Have you already assigned an SSH key to the repository on [BorgBase](https://www.borgbase.com), and is this the same key you are using locally? BorgBase shows the key's SHA256 fingerprint under **[SSH Keys](https://www.borgbase.com/ssh)**. You can compare this to your local fingerprint like this:

    ```bash
    ssh-keygen -lf ~/.ssh/id_ed25519
    ```

2. Is SSH using the key you assigned? By default only `~/.ssh/id_[rsa | ed25519 | ecdsa]` are used. If you run Borg from a different user account, the SSH keys will differ too. When using a custom key name, you can add `IdentityFile ~/.ssh/id_custom` to `~/.ssh/config`. Or to only use this key with BorgBase:

    ```ssh-config
    Host *.repo.borgbase.com
        IdentityFile ~/.ssh/id_custom
    ```

3. Is the SSH key you are using encrypted? Encrypted keys need to be unlocked (added to `ssh-agent`) before using them with Vorta, and you may get prompted for a password when using them with Borg directly. They are not well suited for non-interactive use. For most use cases, using an encrypted key doesn't increase security. It's better to use one key per machine and not move it.
4. Is SSH trying too many keys? The maximum number of keys (`MaxAuthTries`) that can be tried per connection is 6. If you have more keys, specify the key to use as shown above.
5. Are the key permissions OK? Private keys and SSH config files (if in use) need to have permissions of `0600`. To change the permissions:

    ```bash
    chmod 0600 ~/.ssh/id_custom ~/.ssh/config
    ```

6. If you still get errors, try to connect to your repository using the `ssh` command with verbose logging enabled:

    ```bash
    ssh -v xxxx@xxxx.repo.borgbase.com
    ```

    This will print a list of keys being tried and potential problems. You won't get a shell at the end, as BorgBase only supports access via `borg`. Once you see `Remote: Key is restricted.`, a `Remote:` line ending in `key options: command` (newer OpenSSH versions), or `PTY allocation request failed on channel 0`, the login step worked.

7. Does the server's SSH host key match the repository's? Hover over the fingerprint icon next to the repository in BorgBase to see the expected fingerprint, then check what your client actually reaches:

    ```bash
    ssh-keyscan -t rsa xxxxx.repo.borgbase.com | ssh-keygen -lf -
    ```

    If it doesn't match, something on the network path is answering on port 22 instead of our server (often a router "SSH inspection"/proxy feature or an ISP middlebox) — this shows up as `Server accepts key` followed immediately by `Permission denied`. Don't delete your `known_hosts` entry; it's what caught the mismatch. Try a different network, such as a phone hotspot, to confirm.

## My SSH Connection Breaks After a Long Backup or Prune Operation

If Borg happens to be busy on the client or server side, it may not send data over the SSH connection for a while. In this case, some ISPs will [terminate](https://anderstrier.dk/2021/01/11/my-isp-is-killing-my-idle-ssh-sessions-yours-might-be-too/) the connection after a period of inactivity, especially if a NAT is involved. You would then see an error like this:

```text
Remote: packet_write_wait: Connection to xxx.xxx.xxx.xxx: Broken pipe
Connection closed by remote host
```

or:

```text
Remote: client_loop: send disconnect: Broken pipe
RemoteRepository: 2.61 kB bytes sent, 1.01 MB bytes received, 52 messages sent
Connection closed by remote host
```

This means the SSH connection has been terminated and Borg is unable to send data to the server-side process. Some possible solutions are:

### Frequent Keepalive Packets

Mostly helpful for long `borg prune` or `borg check` operations running server-side. Have the client send regular keepalive packets while no data is sent by Borg. On the client machine, you can add the configuration below to `~/.ssh/config` or `/etc/ssh/ssh_config`:

```ssh-config
Host *.repo.borgbase.com
    ServerAliveInterval 10
    ServerAliveCountMax 30
```

This configuration means that the client will send a null packet every 10 seconds to keep the connection alive. If it doesn't get a response 30 times, the connection will be closed. BorgBase already has the appropriate `ClientAliveInterval` configuration applied server-side.

### Enable Automatic Retries in Borgmatic

Borgmatic can automatically retry a failed command. To benefit from this feature, add this to your Borgmatic config (`~/.config/borgmatic/config.yaml`):

```yaml
retries: 5
retry_wait: 5
```

### Use an External Retry Mechanism

You can also use your own retry mechanism in a shell script. Borg adds *checkpoint archives* every 30 minutes, so your progress is preserved if a retry is needed. Keep in mind that exit code `1` means Borg encountered warnings and you probably don't want to retry in this case, but check the logs.

### Debug Packet Loss and Unstable Connections

If you suspect routing issues or an unstable network connection (certain residential internet connections come with restricted upload speed), you can run the network tests below: an `mtr` traceroute test to uncover packet loss, or `iperf3` for excessive retransmits.

Traceroute to uncover routing issues and packet loss (takes about 15 minutes to complete):

```bash
mtr -s 1000 -r -c 1000 xxxxx.repo.borgbase.com
```

Network performance test to uncover excessive retransmits and measure bandwidth (contact support to enable this first):

```bash
iperf3 -c xxxxx.repo.borgbase.com
```

For an in-depth discussion on network interruptions, also see Borg issues [#636](https://github.com/borgbackup/borg/issues/636) and [#3988](https://github.com/borgbackup/borg/issues/3988), or [this](https://askubuntu.com/a/354245) and [this](https://unix.stackexchange.com/questions/3026/what-options-serveraliveinterval-and-clientaliveinterval-in-sshd-config-exac) Stack Exchange question.

## What's the Difference Between an SSH Key, SSH Password, SSH Key Passphrase, and Borg Repository Passphrase?

The SSH key is used for *authentication*, while the Borg repository passphrase is used for *encryption*. If you are prompted for an SSH *password*, there is an issue with your SSH key. See [Keys, Passwords and Passphrases](/setup/borg/ssh-keys#keys-passwords-and-passphrases) for the full explanation.

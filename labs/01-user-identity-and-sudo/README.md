# Lab 01: User identity, groups, and `sudo`

**Date:** November 27, 2026  
**Environment:** CentOS Stream 10 virtual machine in VMware Workstation Pro  
**Status:** Initial experiment completed; follow-up tests planned

## Objective

Understand the difference between a logged-in user and a privileged command. Inspect my Linux account, identify my group membership, and test whether `sudo` allows me to inspect a directory protected from ordinary users.

## Core concepts

- **Authentication:** Verifies an identity at login, for example using a password. An ordinary user does **not** need administrator privileges simply to log in.
- **Authorization:** Determines which operations that identity may perform after login.
- **User ID (UID):** Numeric identifier that Linux associates with a user.
- **Group ID (GID):** Numeric identifier for a group; supplementary groups can confer access or administrative rights under relevant policies.
- **`root`:** The superuser account, conventionally UID `0`, with broad administrative power.
- **`sudo`:** Runs an authorized command as another user, usually `root`. Authorization depends on the sudoers policy.
- **`wheel`:** A group commonly granted `sudo` privileges on Red Hat-family Linux systems, subject to its actual configuration.
- **Least privilege:** Give identities and programs only the access needed for their tasks. `sudo` alone does not guarantee least privilege: permissions may still be very broad.

## Commands I ran and what I observed

### 1. Identify the current user

```bash
whoami
```

Observed output:

```text
jakech
```

**Interpretation:** My current shell is operating under the `jakech` account. This command does not show which administrative permissions the account has.

### 2. Inspect numeric identity and groups

```bash
id
```

Relevant excerpt of observed output:

```text
uid=1000(jakech) gid=1000(jakech) groups=1000(jakech),10(wheel)
```

The complete output also includes a `context=...` field associated with SELinux; I will investigate SELinux identities in a future lab.

**Interpretation:** My UID and primary GID are `1000`. The account also belongs to `wheel`, a group commonly used for administrative authorization on CentOS-family systems. Group membership alone is not a complete substitute for inspecting the active sudo policy.

### 3. Run a privileged command

```bash
sudo ls -l /root
```

Observed behavior:

- `sudo` prompted for **my user account's** password.
- The command succeeded.
- The directory listing included an installer-related file, `anaconda-ks.cfg`, owned by `root`.

**Interpretation:** My account is authorized to run that command through `sudo` with elevated privileges. This does **not** prove that direct root login is enabled or disabled. It also does not prove that my `sudo` permissions are narrowly restricted.

![Terminal screenshot documenting `whoami`, `id`, and `sudo ls -l /root`](../../assets/screenshots/01-sudo-root-listing.png)

> **Security note:** I did not open, edit, or publish `/root/anaconda-ks.cfg`. Installer-generated configuration files can contain sensitive system information; a directory listing alone is sufficient evidence for this experiment.

## Why this matters

Linux administrators regularly need to inspect system state, maintain services, install packages, and troubleshoot permissions. Using a normal identity for routine work reduces accidental exposure, while controlled privilege elevation provides a way to perform necessary administrative actions. Whether access is *appropriately limited* depends on the authorization configuration. `sudo` also provides useful attribution for privileged actions.

## What I can conclude so far

1. My shell is running as `jakech`, not as root.
2. My account belongs to the `wheel` group.
3. My account can successfully run `sudo ls -l /root` in this VM.
4. Logging in and receiving permission to run administrative commands are separate concepts.

## Follow-up experiments (not yet executed)

Run each command in the VM, capture its **actual** output, and document any surprises.

| Command | What to investigate |
| --- | --- |
| `ls -ld /root` | Who owns the directory, and what do its permissions mean? |
| `ls -l /root` | Can my normal user list the directory without elevation? |
| `sudo whoami` | Which user identity executes a command under default `sudo` behavior? |
| `sudo -l` | Which specific commands does the sudoers policy authorize for my user? |
| `getenforce` | What SELinux mode is active on this system? |

Avoid changing the sudoers configuration until you understand the implications and have a VM snapshot or another recovery path. To edit sudoers rules safely in a later lab, learn about `visudo` and `/etc/sudoers.d/`.

## Open questions

- What is the difference between a real UID and an effective UID?
- What are the permissions on `/root`, and how does directory traversal differ from file read access?
- What exactly does my current `sudo -l` policy allow?
- How do SELinux controls interact with traditional Unix permissions?

## Sources and further reading

- [Red Hat Enterprise Linux 10: Managing sudo access](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/security_hardening/managing-sudo-access)
- `man sudo`, `man sudoers`, `man id`, and `man ls`
- O'Reilly Learning (course material consulted privately; explanations here are my own)

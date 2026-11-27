# Learning log

## 2026-11-27 — First Linux identity and sudo lab

**Set up:** CentOS Stream 10 running in VMware Workstation Pro.

**Tried:** `whoami`, `id`, and `sudo ls -l /root`.

**Observed:** The current account was `jakech`; UID and primary GID were `1000`; the account belonged to `wheel`; and a privileged listing of `/root` succeeded after a sudo password prompt.

**Corrected understanding:** Regular Linux login does not inherently require administrative privileges. Authentication and authorization are separate, and `sudo` runs authorized commands with elevated privileges.

**Next:** Compare `ls -l /root` without `sudo` to the privileged command, inspect `sudo -l`, and explore ordinary file permissions.

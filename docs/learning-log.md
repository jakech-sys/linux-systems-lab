# Learning log

## 2026-11-27 — First Linux identity and sudo lab

**Set up:** CentOS Stream 10 running in VMware Workstation Pro.

**Tried:** `whoami`, `id`, and `sudo ls -l /root`.

**Observed:** The current account was `jakech`; UID and primary GID were `1000`; the account belonged to `wheel`; and a privileged listing of `/root` succeeded after a sudo password prompt.

**Corrected understanding:** Regular Linux login does not inherently require administrative privileges. Authentication and authorization are separate, and `sudo` runs authorized commands with elevated privileges.

**Next:** Compare `ls -l /root` without `sudo` to the privileged command, inspect `sudo -l`, and explore ordinary file permissions.

## 2026-11-27 — Filesystem navigation and basic commands

**Tried (visible in screenshot):** `whoami`, `pwd`, `ls`, `touch newfile`, `cat newfile`, `ls -a`, and `cat .bashrc`.

**Observed:** My working directory was `/home/jakech`. After `touch newfile`, the filename appeared in `ls`. `cat newfile` printed no visible content. `ls -a` revealed dot-prefixed entries, and the visible beginning of `.bashrc` conditionally sourced `/etc/bashrc`.

**Also studied (not shown executing):** `passwd`, Bash `help`, and the distinction between short (`-a`) and long (`--all`) options.

**Important takeaways:** Dotfiles are hidden from ordinary `ls`, not protected by that naming convention. I should verify file contents and metadata rather than infer too much from a directory listing. Different commands support different options and help interfaces.

**Next:** Compare `ls -a` with `ls --all`; examine `ls -l`, `wc -c`, `stat`, `type`, `man`, and Bash `help`.

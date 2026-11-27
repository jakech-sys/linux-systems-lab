# Linux Systems Lab

Hands-on Linux administration labs, experiments, and troubleshooting notes using **CentOS Stream 10** in **VMware Workstation Pro**.

## Purpose

This repository documents my progress from Linux fundamentals toward practical systems and infrastructure engineering. I use each lab to connect a concept to actual commands, observe system behavior, verify my understanding, and explain why the concept matters in a real environment.

This is a **learning-in-public lab notebook**, not a claim of production experience. My goal is to build reproducible evidence of what I can explain, configure, and troubleshoot independently.

## Lab environment

| Component | Setup |
| --- | --- |
| Virtualization | VMware Workstation Pro |
| Guest operating system | CentOS Stream 10 |
| Interface | Linux terminal |
| Learning resources | O'Reilly Learning, Red Hat documentation, manual pages, and hands-on experiments |

> This is a personal learning environment. I document command results from my VM, which may differ from other installations.

## Labs

| Lab | Topic | Skills practiced | Status |
| --- | --- | --- | --- |
| [01](labs/01-user-identity-and-sudo/README.md) | User identity, groups, and `sudo` | Inspecting identity and testing privileged commands | Initial experiment complete |
| [02](labs/02-filesystem-navigation-and-basic-commands/README.md) | Navigation, files, hidden entries, and command help | `whoami`, `pwd`, `ls`, `touch`, `cat`; studied `passwd` and `help` | Screenshot-backed experiment complete; follow-ups planned |

For the next subjects I plan to explore, see [the roadmap](docs/roadmap.md). For dated reflections, see [the learning log](docs/learning-log.md).

## How I document a lab

Each lab records:

1. **Objective:** What question am I trying to answer?
2. **Concept:** What is the underlying Linux mechanism?
3. **Experiment:** Which commands did I run, and why?
4. **Evidence:** What did the system actually return?
5. **Interpretation:** What do those results prove, and what do they *not* prove?
6. **Security and operational relevance:** When does this matter to a Linux administrator?
7. **Next experiment:** How can I test the limits of my understanding?

I distinguish observed behavior from expected behavior. Unexecuted follow-up commands are clearly labeled as such.

## Repository layout

```text
linux-systems-lab/
├── README.md
├── .gitignore
├── assets/
│   └── screenshots/
│       ├── 01-sudo-root-listing.png
│       └── 02-filesystem-basic-commands.png
├── docs/
│   ├── learning-log.md
│   └── roadmap.md
└── labs/
    ├── 01-user-identity-and-sudo/
    │   └── README.md
    ├── 02-filesystem-navigation-and-basic-commands/
    │   └── README.md
    └── _template/
        └── README.md
```

## Security and documentation practices

- I do not commit passwords, private keys, tokens, VM disk images, or sensitive configuration files.
- I review screenshots and terminal output before publishing them.
- I use a non-root account for ordinary work and elevate privileges only when an operation requires it.
- I recognize that `sudo` permissions can be broad: the **principle of least privilege** depends on the actual policy, not merely on using `sudo`.
- I summarize concepts in my own words and link to original sources rather than copying paid course materials.

## References

- [Red Hat Enterprise Linux 10: Managing sudo access](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/security_hardening/managing-sudo-access)
- [GitHub: About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- Local manual pages: `man sudo`, `man sudoers`, `man id`, `man ls`

---

**Current focus:** Linux identities, filesystem navigation, file metadata, and shell documentation.

# Lab 02: Filesystem navigation, files, and command help

**Date:** November 27, 2026  
**Environment:** CentOS Stream 10 in VMware Workstation Pro, Bash terminal  
**Status:** Screenshot-backed experiments completed for `whoami`, `pwd`, `ls`, `touch`, and `cat`; `passwd`, `help`, and additional options studied but not demonstrated in this screenshot

## Objective

Learn to identify my current user and location, explore directory contents, create a file, inspect text files, find hidden configuration files, and use command documentation. I also want to distinguish short options (`-a`) from long options (`--all`) and recognize that options differ between programs.

## Concepts in my own words

- **Working directory:** The directory a process treats as its current location. Relative paths are interpreted from here.
- **Absolute path:** A path beginning at `/`, such as `/home/jakech`.
- **Relative path:** A path interpreted from the current working directory, such as `newfile` or `.bashrc`.
- **Directory listing:** An inspection of the names stored in a directory; it is not the same as reading each file.
- **Hidden file (dotfile):** A filename beginning with `.`, such as `.bashrc`. Ordinary `ls` omits such entries unless requested. A leading dot does not itself make the file secret or access-controlled.
- **Shell configuration:** Settings and commands read by a shell in certain startup situations. `~/.bashrc` is commonly used for interactive Bash configuration; precisely when it runs depends on shell startup mode and other startup files.
- **Command option:** A parameter that changes a command's behavior. Common Unix conventions include `-a` for a short option and `--all` for a long option, but not every command follows or supports the same conventions.

## Actual experiment and observations

The following commands and observations are taken from **my terminal screenshot**. Only visible output is documented as observed.

### 1. Identify my current account

```bash
whoami
```

Observed output:

```text
jakech
```

**Why I ran it:** Before accessing or modifying files, it is useful to know which user identity the shell is using. `whoami` reports the effective username; it does not show every group or privilege assigned to the account (see Lab 01 for `id`).

### 2. Locate my current directory

```bash
pwd
```

Observed output:

```text
/home/jakech
```

**Why I ran it:** The working directory determines where relative paths refer. This matters because `touch newfile` will act on `newfile` in my current directory.

### 3. List directory contents

```bash
ls
```

Observed entries included:

```text
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos
```

**Why I ran it:** A directory listing helps me discover the names of available files and subdirectories before I navigate or edit them. The display was arranged in columns by the terminal; layout may vary.

### 4. Create a file and confirm its name appears

```bash
touch newfile
ls
```

**Observed:** The second listing included a new entry named `newfile`.

**Interpretation:** In this context, `touch` created a file that did not previously appear in the listing. When a file already exists, `touch` typically updates its access and modification timestamps rather than replacing its contents. The screenshot does not independently show the file's size, type, or timestamps.

### 5. Read the new file

```bash
cat newfile
```

**Observed:** There was no visible file content printed before the next shell prompt.

**Interpretation:** This is consistent with a newly created, empty file. I can verify its size in a later experiment with `wc -c newfile` or `ls -l newfile` rather than relying only on what appears on screen.

### 6. Show hidden directory entries

```bash
ls -a
```

**Observed:** The listing now included entries such as `.`, `..`, `.bashrc`, `.bash_profile`, `.bash_history`, `.cache`, `.config`, and `.local`, in addition to visible files and folders.

**Interpretation:** `-a` means *all* for GNU `ls`, including dot-prefixed entries normally omitted. `.` is the current directory and `..` is its parent. Hidden files are not inherently protected from reading; actual access depends on permissions and other security controls.

### 7. Examine a Bash configuration file

```bash
cat .bashrc
```

The screenshot shows this beginning of the file:

```bash
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
    . /etc/bashrc
fi
```

**Interpretation:** The visible section tests whether `/etc/bashrc` is a regular file and, if so, sources it into the current shell context. The dot command (`.`) means *source a shell file*, unlike the leading dot in `.bashrc`, which is simply part of a filename. The screenshot shows only the beginning of `.bashrc`, not its complete contents.

![Screenshot of my filesystem and Bash configuration experiments](../../assets/screenshots/02-filesystem-basic-commands.png)

## Commands I studied beyond the screenshot

These concepts are part of my learning notes, **not claims of terminal output captured above**.

| Command | What it does | Practical use | Important nuance |
| --- | --- | --- | --- |
| `passwd` | Changes an account password, subject to permissions and policy. | Manage authentication credentials. | It is interactive; passwords should never be copied into screenshots or README files. |
| `help` | Shows documentation for Bash built-in commands. | Understand shell features such as `cd`, `pwd`, and `read`. | `help` does not generally document external programs such as `ls`. |
| `man ls` | Opens a manual page for `ls` if `man`/manual pages are installed. | Check usage and option semantics. | `man` is a separate documentation tool, not an option of `ls`. |
| `ls --help` | Prints usage information for GNU `ls`. | Learn available short and long `ls` options. | `--help` is common, not universal. |

### Short and long options

Options can change what a command displays or how it operates. For GNU `ls`, the following two commands are equivalent:

```bash
ls -a       # short option: -a
ls --all    # long option: --all
```

Some short options can be combined, for example:

```bash
ls -la      # -l (long listing format) plus -a (show hidden entries)
```

**Important distinctions:**

1. A single hyphen `-` typically introduces a short option; two hyphens `--` typically introduce a long option, but this is a convention rather than a guarantee for every command.
2. A standalone `--` often means **end of options**. It is not itself a long-option name. For example, `ls -- -example` asks `ls` to treat `-example` as a filename rather than an option (if that file exists).
3. Shell built-ins and external programs may use different option syntax. For example, `help pwd` can describe the Bash `pwd` built-in; `ls --help` is documentation provided by the GNU `ls` program. Do not assume `help ls` is valid or that all commands accept `--help`.
4. `passwd` changes credentials, so I should study its manual page and authentication implications before running it just for experimentation.

## Why this matters to infrastructure and platform engineering

- **Accuracy:** `pwd` and careful path handling help prevent operating on the wrong file or directory, especially when scripts automate tasks.
- **Troubleshooting:** `ls` and `cat` are basic tools for finding and reading configuration and log files (subject to access controls and suitable file types).
- **Shell behavior:** Files such as `.bashrc` can influence an interactive shell's environment. Understanding how startup configuration is loaded makes debugging easier.
- **Security:** Hidden files are not a security boundary; protect sensitive information with appropriate permissions and secrets-management practices.
- **Self-sufficiency:** Learning `help`, `man`, and `--help` builds a habit of checking authoritative usage information rather than guessing at command behavior.

## Follow-up experiments (not yet executed or not evidenced here)

For each experiment: **predict the outcome, run it on the VM, record the actual result, and explain the difference**.

| Experiment | Question to answer |
| --- | --- |
| `ls -l newfile` | What are the file's type, permissions, size, owner, and timestamp? |
| `wc -c newfile` | Does the file contain exactly zero bytes? |
| `ls --all` and `ls -a` | Do the two options produce equivalent results? |
| `ls -la` | What additional metadata does the `-l` option display? |
| `type ls`, `type pwd`, `type help` | Which commands are external programs and which are Bash built-ins? |
| `help pwd` and `ls --help` | How does built-in documentation differ from external-command help? |
| `printf 'Hello, Linux!\n' > practice.txt` followed by `cat practice.txt` | What changes when a file actually has content? |
| `stat newfile`, then `touch newfile`, then `stat newfile` | Which timestamps change when `touch` operates on an existing file? |

> **Caution:** Read commands carefully before executing them, especially those involving redirection (`>`), deletion, privilege elevation, or account changes. Use disposable practice files. Do not publish the contents of `.bash_history`, passwords, private keys, or other secrets.

## Reflection

This lab helped me connect commands to observable behavior. I know how to verify my identity and location, inspect directory entries, create a simple file, and discover hidden shell files. My next step is to inspect file metadata and learn the difference between *seeing a filename*, *reading its contents*, and *having permission to change it*.

## References and further reading

- O'Reilly Learning: Linux course content used for study; these notes describe my own experiments and interpretations.
- Local documentation to explore: `man ls`, `man touch`, `man cat`, `man passwd`, `man bash`, `help pwd`, `help help`.
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/)

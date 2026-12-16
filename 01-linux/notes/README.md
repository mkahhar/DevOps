# Linux Fundamentals – Module 01

## Overview

This module covered the fundamental Linux skills required for DevOps, including filesystem navigation, user administration, permissions, process management and remote server access.

## Table of Contents

1. [Linux Introduction](#1-linux-introduction)
2. [Filesystem and Navigation](#2-filesystem-and-navigation)
3. [File and Directory Management](#3-file-and-directory-management)
4. [Editing and Viewing Files](#4-editing-and-viewing-files)
5. [Searching and Text Processing](#5-searching-and-text-processing)
6. [User and Group Management](#6-user-and-group-management)
7. [Elevating Privileges](#7-elevating-privileges)
8. [Permissions and Ownership](#8-permissions-and-ownership)
9. [Package Management](#9-package-management)
10. [Environment Variables and Scripts](#10-environment-variables-and-scripts)
11. [Processes](#11-processes)
12. [Shells and Command Execution](#12-shells-and-command-execution)
13. [Standard Streams](#13-standard-streams)
14. [Aliases and Shortcuts](#14-aliases-and-shortcuts)
15. [SSH](#15-ssh)
16. [Networking Basics](#16-networking-basics)

---

## 1. Linux Introduction

- Linux is an open-source operating system widely used in DevOps and cloud computing.
- The Linux kernel manages hardware and system resources.
- Linux distributions combine the kernel with utilities and other software.
- Major distribution families include Red Hat, SUSE and Debian.
- Virtualisation allows Linux to run without replacing the host operating system.
- A shell interprets commands and instructs the operating system to execute them.

A Linux command consists of a command, optional flags and arguments.

```bash
ls -a /home
```

---

## 2. Filesystem and Navigation

Linux uses a hierarchical filesystem starting from the root directory (/).

### Important Directories

| Directory | Purpose |
|---|---|
| / | Root of the filesystem |
| /home | User home directories |
| /bin | Essential command binaries |
| /sbin | System administration binaries |
| /etc | Configuration files |
| /tmp | Temporary files |
| /var | Variable data and logs |
| /usr | Programs and utilities |
| /dev | Device files |
| /opt | Optional software |
| /root | Root user's home directory |

### Commands

- `pwd` - Display the current working directory.
- `cd` - Change directory.
- `cd ..` - Navigate to the parent directory.
- `cd ~` - Navigate to the user's home directory.
- `ls -la` - List detailed contents, including hidden files.
- `ls -lh` - Display human-readable file sizes.
- `ls -R` - List directory contents recursively.
- `which` - Locate a command executable.
- `man` - Access command documentation.

### Absolute vs Relative Paths

- Absolute paths start from the root directory.
- Relative paths start from the current working directory.

```bash
cd /usr/local/lib
cd local/lib
```

---

## 3. File and Directory Management

### Commands

- `mkdir` - Create directories.
- `mkdir -p` - Create nested directories.
- `touch` - Create files or update timestamps.
- `cp` - Copy files.
- `cp -r` - Copy directories recursively.
- `mv` - Move or rename files and directories.
- `rm` - Remove files.
- `rm -r` - Remove directories recursively.
- `rmdir` - Remove empty directories.

### Examples

```bash
mkdir -p test/test1/test2
touch lesson{1..5}.txt
cp lesson1.txt lesson1_backup.txt
cp -r terraform terraform_backup
mv lesson1.txt test/
```

---

## 4. Editing and Viewing Files

Practised editing files using Vim and Nano, and viewing file contents using Linux commands.

### Vim Commands

| Command | Purpose |
|---|---|
| i | Enter insert mode |
| Esc | Return to normal mode |
| :wq | Save and quit |
| :q! | Quit without saving |
| dd | Delete a line |
| yy | Copy a line |
| p | Paste |
| gg | Navigate to the first line |
| G | Navigate to the last line |
| /text | Search for text |
| :set number | Display line numbers |

### File Viewing Commands

- `cat` - Display file contents.
- `less` - Navigate through large files.
- `head` - Display the first lines of a file.
- `tail` - Display the last lines of a file.
- `tail -f` - Monitor file updates in real time.
- `echo` - Display text or write text to a file using redirection.

### Examples

```bash
echo "Hello" > file.txt
echo "Linux" >> file.txt
head -n 10 file.txt
tail -f /var/log/auth.log
```

---

## 5. Searching and Text Processing

Practised filtering, extracting and modifying text using Linux utilities.

### Commands

- `grep` - Search for patterns in text.
- `grep -i` - Perform a case-insensitive search.
- `grep -v` - Exclude matching lines.
- `awk` - Extract and process fields.
- `sed` - Modify or replace text.
- `find` - Search for files and directories.
- `wc -l` - Count lines.

### Examples

Count failed authentication attempts:

```bash
grep -i "failed" /var/log/auth.log | wc -l
```

Extract specific columns:

```bash
awk '{print $1,$2}' employees.txt
```

Replace text within a file:

```bash
sed -i 's/Stopped/Running/g' servers.txt
```

Search for text files:

```bash
find /home -name "*.txt"
```

---

## 6. User and Group Management

Linux uses users and groups to manage access to system resources.

### Commands

- `whoami` - Display the current user.
- `id` - Display user and group information.
- `useradd` - Create a user.
- `adduser` - Create a user interactively.
- `passwd` - Set or change a password.
- `su` - Switch users.
- `userdel` - Delete a user.
- `groupadd` - Create a group.
- `groupdel` - Delete a group.
- `groups` - Display group memberships.
- `getent group` - Display group information.
- `usermod -aG` - Add a user to supplementary groups.
- `gpasswd -d` - Remove a user from a group.

### Examples

```bash
sudo useradd -m ahmed
sudo passwd ahmed
sudo groupadd devops
sudo usermod -aG devops ahmed
getent group devops
sudo gpasswd -d ahmed devops
```

---

## 7. Elevating Privileges

- The root user has unrestricted administrative access.
- Sudo allows authorised users to execute commands with elevated privileges.
- Administrative access should be restricted to authorised users.

### Commands

```bash
sudo apt update
sudo su
getent group sudo
sudo usermod -aG sudo ahmed
sudo visudo
sudo less /var/log/auth.log
```

---

## 8. Permissions and Ownership

Linux permissions are assigned to three categories:

- User (owner)
- Group
- Other

### Permission Values

| Permission | Symbol | Numeric Value |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |
| No permission | - | 0 |

### Common Permissions

| Numeric | Symbolic |
|---|---|
| 755 | rwxr-xr-x |
| 644 | rw-r--r-- |
| 600 | rw------- |
| 700 | rwx------ |

### Commands

- `chmod` - Change permissions.
- `chown` - Change ownership.
- `chgrp` - Change group ownership.

### Examples

```bash
chmod 755 script.sh
chmod u+x script.sh
chmod 600 private-key.pem
sudo chown ahmed:devops file.txt
sudo chown -R ahmed:devops my_directory/
sudo chgrp devops file.txt
```

---

## 9. Package Management

Package managers are used to install, update and remove software.

- Ubuntu and Debian use APT.
- Red Hat distributions use YUM or DNF.
- Repositories store software packages.
- Dependencies are additional packages required by software.

### APT Commands

```bash
sudo apt update
sudo apt upgrade
apt search nginx
apt show nginx
sudo apt install nginx
sudo apt remove nginx
```

---

## 10. Environment Variables and Scripts

Environment variables store values that can be accessed by applications, scripts and processes.

### Commands

- `env` - Display environment variables.
- `export` - Set an environment variable.
- `echo $VAR` - Display a variable's value.
- `echo $PATH` - Display executable search paths.
- `source` - Execute a configuration file in the current shell.

### Examples

```bash
export MYVAR="Hello"
echo $MYVAR
export PATH=$PATH:/home/ahmed
source ~/.zshrc
```

Persistent variables can be configured in shell configuration files such as .bashrc and .zshrc.

### Basic Shell Script

```bash
#!/bin/bash

echo "Hello, $USER! Welcome to $HOSTNAME."
```

Make the script executable and run it:

```bash
chmod +x script.sh
./script.sh
```

---

## 11. Processes

A process is a running instance of a program. Each process has a unique process ID (PID).

### Commands

- `ps` - Display processes.
- `ps aux` - Display running processes across users.
- `ps -u` - Display processes for a specific user.
- `pgrep` - Find process IDs by name.
- `pkill` - Signal processes by name.
- `kill` - Send a signal to a process.
- `top` - Monitor processes in real time.
- `htop` - Interactive process monitoring.
- `fg` - Resume a job in the foreground.

### Process Signals

- SIGTERM (15) - Request graceful termination.
- SIGKILL (9) - Force termination.

### Examples

```bash
ps aux | grep nginx
pgrep nginx
kill 2015
top
```

---

## 12. Shells and Command Execution

The shell acts as an interface between the user and the operating system.

Explored Bash and Zsh, including shell configuration, command execution and customisation.

### Commands

```bash
echo $SHELL
cat /etc/shells
bash
zsh
chsh -s /bin/zsh
```

---

## 13. Standard Streams

Linux uses three standard streams for command input and output.

| Stream | Description | File Descriptor |
|---|---|---|
| stdin | Standard input | 0 |
| stdout | Standard output | 1 |
| stderr | Standard error | 2 |

### Redirection and Pipes

- `>` - Redirect output and overwrite a file.
- `>>` - Append output to a file.
- `2>` - Redirect standard error.
- `&>` - Redirect standard output and error in Bash.
- `|` - Pass the output of one command to another.
- `/dev/null` - Discard unwanted output.

### Examples

```bash
ls > output.txt
ls >> output.txt
ls /invalid 2> errors.txt
ls | grep ".txt"
head -n 10 file.txt | tail -n 5
```

---

## 14. Aliases and Shortcuts

Aliases provide shortcuts for frequently used commands.

```bash
alias ll='ls -la'
alias
source ~/.zshrc
```

Persistent aliases can be added to shell configuration files.

### Useful Shortcuts

| Shortcut | Purpose |
|---|---|
| Ctrl + C | Interrupt a running command |
| Ctrl + Z | Suspend a process |
| Ctrl + L | Clear the terminal |
| Ctrl + R | Search command history |
| Ctrl + D | End input or exit a shell |
| Tab | Autocomplete |
| !! | Repeat the previous command |
| history | Display command history |

---

## 15. SSH

Secure Shell (SSH) enables secure remote access to Linux servers.

Practised remote connections through OverTheWire Bandit.

### SSH Syntax

```bash
ssh -p PORT username@hostname
```

### Example

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

---

## 16. Networking Basics

Introduced essential Linux networking and connectivity commands.

| Command | Purpose |
|---|---|
| ping | Test network connectivity |
| ip addr | Display network interfaces and IP addresses |
| netstat -tuln | Display listening TCP and UDP sockets |
| ss -tuln | Modern alternative to netstat |

These concepts are explored further in Module 04 - Networking.

---

## Practical Labs

- [OverTheWire Bandit](../labs/)

---

## Skills Developed

- Linux filesystem navigation and administration.
- File and directory management.
- Text searching, filtering and processing.
- User, group and permission management.
- Software installation and package management.
- Environment variables and basic shell scripting.
- Process management and monitoring.
- Input/output redirection and command pipelines.
- Secure remote server access.
- Basic network troubleshooting.

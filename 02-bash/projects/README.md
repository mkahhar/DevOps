# Bash Projects

## Overview

This section documents the practical Bash scripting assignments
completed during the CoderCo DevOps Academy Bash module.

These challenges demonstrate my ability to apply Bash scripting
to automate file operations, validate user input, perform backups
and monitor system resources.

## Table of Contents

- [Challenge 1 - Basic Arithmetic Calculator](#challenge-1---basic-arithmetic-calculator)
- [Challenge 2 - File Operations Script](#challenge-2---file-operations-script)
- [Challenge 3 - File Checker with Permissions](#challenge-3---file-checker-with-permissions)
- [Challenge 4 - Backup Script for Text Files](#challenge-4---backup-script-for-text-files)
- [Challenge 5 - System Monitor Script](#challenge-5---system-monitor-script)

---

## Challenge 1 - Basic Arithmetic Calculator

### Objective

Create a Bash script that performs basic arithmetic operations
using two numbers provided by the user.

### Requirements

- Prompt the user for two numbers.
- Perform addition, subtraction, multiplication and division.
- Display the results.
- Handle division by zero.

### Solution

![Calculator Script](screenshots/01-calculator-script.png)

### Output

![Calculator Output](screenshots/01-calculator-output.png)

### What I Learned

- Capturing user input using `read`.
- Storing values in variables.
- Performing arithmetic operations using `$(( ))`.
- Implementing conditional logic using `if` and `else`.
- Using `-eq` for numerical comparisons.
- Preventing division-by-zero errors.

---

## Challenge 2 - File Operations Script

### Objective

Automate directory and file creation using Bash scripting.

### Requirements

- Create a directory called `bash_demo`.
- Navigate into the directory.
- Create a file called `demo.txt`.
- Write text containing the current date to the file.
- Display the file contents.

### Solution

![File Operations Script and Output](screenshots/02-file-operations.png)

### What I Learned

- Storing file and directory names in variables.
- Creating directories and files using `mkdir` and `touch`.
- Using command substitution to capture the current date.
- Formatting dates using `date`.
- Writing to files using output redirection (`>`).
- Displaying file contents using `cat`.

### Additional Implementation

- Used `mkdir -p` to handle existing directories.
- Used `|| exit 1` to terminate the script if changing
  directory fails.
- Quoted variables to handle paths containing spaces.

---

## Challenge 3 - File Checker with Permissions

### Objective

Create a script that checks whether a file exists and
determines its read, write and execute permissions.

### Requirements

- Prompt the user for a filename.
- Check whether the file exists.
- Check whether the file is readable, writable and executable.
- Display appropriate messages for each permission.

### Solution

![File Checker Script](screenshots/03-file-checker-script.png)

### Output

![File Checker Output](screenshots/03-file-checker-output.png)

### What I Learned

- Using `-f` to check whether a regular file exists.
- Using `!` to reverse a condition.
- Checking permissions using `-r`, `-w` and `-x`.
- Implementing multiple conditional statements.
- Using exit codes to terminate scripts when errors occur.

### Additional Implementation

Tested the script against three different scenarios:

- `/etc/passwd` - A file with restricted permissions.
- `calculator.sh` - A readable, writable and executable file.
- `nonexistent.sh` - A file that does not exist.

---

## Challenge 4 - Backup Script for Text Files

### Objective

Automate the backup of text files from a user-specified
directory into a timestamped backup directory.

### Requirements

- Prompt the user for a source directory.
- Create a backup directory if it does not exist.
- Copy all `.txt` files into the backup directory.
- Include a timestamp in the backup directory name.
- Display the number of files backed up.

### Solution

![Backup Script and Output](screenshots/04-backup-script.png)

### What I Learned

- Generating timestamps using command substitution.
- Creating dynamically named directories.
- Using wildcards to match specific file types.
- Copying files using `cp`.
- Combining `ls` and `wc -l` using pipes.
- Capturing command output in variables.

### Additional Implementation

- Used `-d` to validate the source directory.
- Used `exit 1` to handle invalid directories.
- Tested the script with valid and nonexistent directories.

---

## Challenge 5 - System Monitor Script

**Bonus Challenge**

### Objective

Create a system monitoring script that collects resource
usage information and saves it to a timestamped log file.

### Requirements

- Display current CPU usage.
- Display total, used and free memory.
- Display disk usage.
- Display the top five processes by memory usage.
- Save the output to a timestamped log file.

### Solution

![System Monitor Script](screenshots/05-system-monitor-script.png)

### Output

![System Monitor Output](screenshots/05-system-monitor-output.png)

### Log File Verification

![System Monitor Log File](screenshots/05-system-monitor-log.png)

### What I Learned

- Monitoring CPU usage using `top` and `grep`.
- Monitoring memory usage using `free -h`.
- Monitoring disk usage using `df -h`.
- Retrieving process information using `ps`.
- Sorting processes by memory usage.
- Limiting command output using `head`.
- Grouping multiple commands using curly braces.
- Using `tee` to display output in the terminal while
  simultaneously saving it to a log file.

This script demonstrates how native Linux commands can be
combined to automate system monitoring and support
troubleshooting.

---

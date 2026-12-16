# Bash Scripting - Notes

## Overview

This module focused on Bash scripting and using Linux commands to automate repetitive tasks, process files, handle user input and manage system resources.

I developed an understanding of scripting fundamentals, conditional logic, loops, functions, error handling and practical automation.

## Table of Contents

- [1. Bash Scripting Fundamentals](#1-bash-scripting-fundamentals)
- [2. Variables and Arrays](#2-variables-and-arrays)
- [3. Parameters and User Input](#3-parameters-and-user-input)
- [4. Arithmetic Expansion](#4-arithmetic-expansion)
- [5. Conditional Statements](#5-conditional-statements)
- [6. Loops](#6-loops)
- [7. Break and Continue](#7-break-and-continue)
- [8. Functions](#8-functions)
- [9. Input Validation and Sanitisation](#9-input-validation-and-sanitisation)
- [10. Error Handling and Exit Codes](#10-error-handling-and-exit-codes)
- [11. Debugging](#11-debugging)
- [12. Environment Variables and PATH](#12-environment-variables-and-path)
- [13. File Operations](#13-file-operations)
- [14. File Checksums](#14-file-checksums)
- [15. Practical Automation](#15-practical-automation)

---

## 1. Bash Scripting Fundamentals

Bash scripts contain a series of commands that can be executed automatically.

### Creating and Running a Script

```bash
touch script.sh
vim script.sh
chmod +x script.sh
./script.sh
```

Basic script:

```bash
#!/bin/bash

# Display a message
echo "Hello World"
```

### Key Concepts

- `#!/bin/bash` - Shebang specifying the Bash interpreter.
- `chmod +x` - Makes a script executable.
- `./script.sh` - Executes a script from the current directory.
- `bash script.sh` - Runs a script using Bash.
- `sh script.sh` - Runs a script using the system's sh interpreter.
- `#` - Adds comments or temporarily disables code.

Bash-specific syntax may not work when a script is executed using `sh`.

---

## 2. Variables and Arrays

Variables store values that can be accessed and reused throughout a script.

```bash
name="Ahmed"
count=10

echo "Hello, $name"
echo "${count}"
```

There must be no spaces around the assignment operator (`=`).

### Arrays

Arrays store multiple values.

```bash
fruits=("apple" "banana" "orange")

echo "${fruits[0]}"
echo "${fruits[@]}"
echo "${#fruits[@]}"
```

- `${fruits[0]}` - Accesses the first element.
- `${fruits[@]}` - Retrieves all elements.
- `${#fruits[@]}` - Returns the number of elements.

Array indexing starts at zero.

---

## 3. Parameters and User Input

Parameters allow values to be passed to a script when it is executed.

```bash
./script.sh Ahmed 25
```

```bash
#!/bin/bash

echo "Name: $1"
echo "Age: $2"
echo "Number of arguments: $#"
```

### Special Parameters

- `$0` - Script name as invoked.
- `$1`, `$2`, `$3` - Positional arguments.
- `$@` - All arguments.
- `$#` - Number of arguments.
- `$?` - Exit status of the previous command.

### User Input

The `read` command captures input while a script is running.

```bash
read -p "Enter your name: " name

echo "Hello, $name"
```

Parameters and user input make scripts more dynamic and interactive.

---

## 4. Arithmetic Expansion

Arithmetic expansion performs integer calculations within Bash scripts.

Syntax:

```bash
$((expression))
```

Example:

```bash
num1=10
num2=5

echo $((num1 + num2))
echo $((num1 - num2))
echo $((num1 * num2))
echo $((num1 / num2))
```

### Arithmetic Operators

- `+` - Addition
- `-` - Subtraction
- `*` - Multiplication
- `/` - Integer division
- `%` - Remainder
- `++` - Increment

Arithmetic expansion can also be combined with command-line arguments.

```bash
length=$1
width=$2

area=$((length * width))

echo "Area: $area"
```

---

## 5. Conditional Statements

Conditional statements allow scripts to make decisions based on whether conditions are true or false.

### If, Elif and Else

```bash
age=20

if [ "$age" -gt 18 ]; then
    echo "Over 18"
elif [ "$age" -eq 18 ]; then
    echo "Exactly 18"
else
    echo "Under 18"
fi
```

### Numerical Comparison Operators

- `-eq` - Equal to
- `-ne` - Not equal to
- `-gt` - Greater than
- `-lt` - Less than
- `-ge` - Greater than or equal to
- `-le` - Less than or equal to

### String Comparison Operators

- `==` - Equal to
- `!=` - Not equal to
- `-z` - String is empty
- `-n` - String is not empty

### Logical Operators

- `&&` - AND
- `||` - OR
- `!` - NOT

```bash
if [[ "$age" -ge 18 && "$age" -le 65 ]]; then
    echo "Age is within range"
fi
```

### Nested If Statements

An if statement can be placed inside another if statement to evaluate additional conditions.

```bash
age=20
grade=85

if [ "$age" -gt 18 ]; then
    if [ "$grade" -ge 80 ]; then
        echo "Eligible for scholarship"
    fi
fi
```

### File Tests

- `-f` - Regular file exists
- `-d` - Directory exists
- `-r` - File is readable
- `-w` - File is writable
- `-x` - File is executable

```bash
if [ -f "$filename" ]; then
    echo "File exists"
fi
```

`[ ]` provides traditional conditional syntax, while `[[ ]]` provides enhanced Bash conditional functionality.

---

## 6. Loops

Loops automate repetitive tasks by repeatedly executing a block of code.

### While Loops

Execute commands whilst a condition remains true.

```bash
count=1

while [ "$count" -le 5 ]; do
    echo "$count"
    ((count++))
done
```

### For Loops

Execute commands over a sequence of values.

```bash
for i in {1..5}; do
    echo "$i"
done
```

### Arithmetic For Loops

```bash
for ((i=1; i<=5; i++)); do
    echo "$i"
done
```

### Looping Through Arrays

```bash
fruits=("apple" "banana" "orange")

for fruit in "${fruits[@]}"; do
    echo "$fruit"
done
```

### Using Command Substitution

```bash
for number in $(seq 1 5); do
    echo "$number"
done
```

### Key Differences

- While loops are useful when repetition depends on a condition.
- For loops are useful when processing a known sequence or collection of values.

---

## 7. Break and Continue

Loop control statements provide additional control over iterations.

- `break` - Immediately exits the current loop.
- `continue` - Skips the current iteration.

```bash
for i in {1..5}; do
    if [ "$i" -eq 3 ]; then
        continue
    fi

    echo "$i"
done
```

Output:

```text
1
2
4
5
```

When using `continue` within a while loop, ensure that the counter is updated where necessary to prevent infinite loops.

---

## 8. Functions

Functions are reusable blocks of code that improve script organisation and reduce repetition.

### Defining and Calling Functions

```bash
greet() {
    echo "Hello World"
}

greet
```

### Functions with Parameters

```bash
greet_person() {
    local name="$1"
    echo "Hello, $name"
}

greet_person "Ahmed"
```

The `local` keyword limits a variable's scope to the function.

Within a function, `$1`, `$2`, `$@` and `$#` refer to arguments passed to that function.

### Command Substitution

Command substitution executes a command and captures its output.

```bash
current_date=$(date)
echo "$current_date"
```

### Important Syntax

- `$variable` - Retrieves a variable's value.
- `${array[@]}` - Retrieves array elements.
- `$(command)` - Captures command output.
- `$((expression))` - Performs arithmetic calculations.

---

## 9. Input Validation and Sanitisation

Handling unexpected input makes scripts more reliable.

- Input validation checks whether input meets the required criteria.
- Input sanitisation modifies input to meet the required format.

### Input Validation

```bash
validate_age() {
    local age="$1"

    if ! [[ "$age" =~ ^[0-9]+$ ]]; then
        echo "Invalid age"
        return 1
    fi

    return 0
}
```

The regular expression checks whether the input contains only digits.

### Input Sanitisation

```bash
sanitize_string() {
    local input="$1"
    echo "${input//[^a-zA-Z0-9]/}"
}

username=$(sanitize_string "Ahmed-123")
echo "$username"
```

Output:

```text
Ahmed123
```

---

## 10. Error Handling and Exit Codes

Error handling prevents scripts from continuing incorrectly when unexpected problems occur.

### Exit Codes

- `0` - Successful execution.
- Non-zero - Unsuccessful execution or another non-success status.
- `$?` - Retrieves the previous command's exit status.

```bash
ls
echo $?
```

### Exit vs Return

- `exit 1` - Terminates the entire script with a failure status.
- `return 1` - Terminates the current function with a failure status.
- `exit 0` / `return 0` - Indicates success.

### Checking Command Availability

```bash
if command -v git > /dev/null 2>&1; then
    echo "Git is available"
else
    echo "Git is not installed"
fi
```

### Handling Division by Zero

```bash
if [ "$num2" -eq 0 ]; then
    echo "Error: Cannot divide by zero"
    exit 1
fi

result=$((num1 / num2))
```

### Handling Failed Commands

```bash
cd "$directory" || exit 1
```

This prevents the script from continuing if it cannot enter the specified directory.

---

## 11. Debugging

Bash provides shell options for error handling and troubleshooting.

### Shell Options

- `set -e` - Exits on unhandled command failures.
- `set -u` - Treats undefined variables as errors.
- `set -x` - Displays commands and expanded values before execution.
- `set +x` - Disables execution tracing.
- `set -eux` - Combines error handling and debugging.
- `set -o errexit` - Equivalent to `set -e`.
- `set -o nounset` - Equivalent to `set -u`.
- `set -o pipefail` - Detects failures within pipelines.

Example:

```bash
#!/bin/bash

set -eu
set -o pipefail

echo "Starting script"
```

These options help identify errors and prevent scripts from continuing in an incorrect state.

---

## 12. Environment Variables and PATH

Environment variables provide information about the system, user and execution environment.

### Common Variables

- `$HOME` - User's home directory.
- `$USER` - Current username.
- `$LOGNAME` - Login name.
- `$SHELL` - Default login shell.
- `$PWD` - Current working directory.
- `$PATH` - Directories searched for executable commands.
- `$OSTYPE` - Operating system type.
- `$LANG` - Language and locale settings.

```bash
echo "$HOME"
echo "$USER"
echo "$PATH"
```

### Running Scripts from Anywhere

Scripts can be placed in directories included in PATH.

```bash
sudo mv greet.sh /usr/local/bin/greet
sudo chmod +x /usr/local/bin/greet

greet
```

### Temporarily Modifying PATH

```bash
export PATH="$PATH:$HOME/my_scripts"
```

### Permanently Modifying PATH

Using Zsh in Ubuntu (WSL):

```bash
echo 'export PATH="$PATH:$HOME/my_scripts"' >> ~/.zshrc

source ~/.zshrc
```

For Bash, the equivalent configuration file is `~/.bashrc`.

---

## 13. File Operations

Bash scripts can automate reading, writing, searching and processing files.

### Reading Files Line by Line

```bash
while IFS= read -r line; do
    echo "$line"
done < "$file_path"
```

- `IFS=` - Preserves leading and trailing whitespace.
- `read -r` - Prevents backslashes from being interpreted as escape characters.
- `<` - Redirects file contents into the loop.

Files can also be processed using pipes and while loops.

### Writing to Files

```bash
echo "Hello World" > file.txt
echo "Additional text" >> file.txt
```

- `>` - Writes output, overwriting existing contents.
- `>>` - Appends output.
- `<` - Redirects input.
- `2>` - Redirects standard error.
- `|` - Passes command output into another command.

### Searching and Sorting Files

```bash
find arena -type f -name "*.txt"
```

Sorting files by size:

```bash
find arena -type f -name "*.txt" -exec ls -lh {} + | sort -k 5,5 -h
```

- `-exec` - Executes a command on matching files.
- `{}` - Represents matching files.
- `+` - Passes multiple matching files to the command together.
- `sort -k 5,5` - Sorts using the fifth column.
- `sort -h` - Sorts human-readable numerical values.

### Additional Commands

```bash
mkdir -p backup
cp source/*.txt backup/
wc -l < file.txt
date +"%Y-%m-%d_%H-%M"
```

These commands are useful for backups, file processing and timestamped logs.

---

## 14. File Checksums

Checksums are values generated from file contents using hashing algorithms.

They are used to verify file integrity and detect changes or corruption.

### Generating Checksums

```bash
md5sum file.txt
sha256sum file.txt
```

- MD5 generates a 32-character hexadecimal checksum.
- SHA-256 generates a 64-character hexadecimal checksum.
- SHA-256 is preferred over MD5 for security-related purposes.

### Comparing Checksums

```bash
checksum1=$(sha256sum file1.txt | awk '{print $1}')
checksum2=$(sha256sum file2.txt | awk '{print $1}')

if [[ "$checksum1" == "$checksum2" ]]; then
    echo "Checksums match"
else
    echo "Checksums do not match"
fi
```

Practical applications include verifying downloads, detecting file modifications and checking backup integrity.

---

## 15. Practical Automation

Throughout this module, I explored how Bash scripting can be applied to system administration and automation tasks.

### System Monitoring Commands

```bash
top -bn1 | grep "Cpu(s)"
free -h
df -h
ps aux --sort=-%mem | head -n 6
```

These commands provide information about:

- CPU usage
- Memory usage
- Disk usage
- Processes consuming the most memory

### Command Grouping and Logging

Curly brackets allow multiple commands to be grouped together.

The `tee` command displays output in the terminal whilst simultaneously saving it to a file.

```bash
{
    echo "System Report"
    date
    free -h
    df -h
} | tee "report_$(date +%Y-%m-%d_%H-%M).log"
```

`tee -a` appends output instead of overwriting existing contents.

### Practical Exercises

- Bash Battle Arena - in-house CoderCo Bash game.

See [Labs](../labs/).

- 5 assignments including the below:
    - Basic arithmetic calculator
    - Automated file and directory creation
    - File checker with permissions
    - Timestamped text file backup script
    - System monitoring and logging script

See [Projects](../projects/).

---

## Skills Developed

- Writing and executing Bash scripts.
- Working with variables, arrays and command-line arguments.
- Implementing conditional logic and loops.
- Creating reusable functions.
- Validating and sanitising user input.
- Handling errors and debugging scripts.
- Working with environment variables and PATH.
- Automating file and directory operations.
- Verifying file integrity using checksums.
- Combining Linux commands within Bash scripts.
- Automating system monitoring, backups and logging.
# Battle Bash Arena

## Overview

Battle Bash Arena is a practical scripting challenge designed to develop Bash scripting skills through progressively more difficult missions.

The challenges cover conditional statements, file manipulation, argument parsing, error handling and combining Linux commands to automate tasks.

## Current Progress

- Current level reached: Level 7
- Status: In progress

This documentation will be updated as I progress through further levels.

## Table of Contents

- [Level 3 - Conditional Statements](#level-3---conditional-statements)
- [Level 4 - File Manipulation](#level-4---file-manipulation)
- [Level 5 - Boss Battle: Combining Basics](#level-5---boss-battle-combining-basics)
- [Level 6 - Argument Parsing](#level-6---argument-parsing)
- [Level 7 - File Sorting Script](#level-7---file-sorting-script)
- [Skills Developed](#skills-developed)

---

## Level 3 - Conditional Statements

### Objective

Write a script that checks whether `hero.txt` exists in the Arena directory and displays an appropriate message.

![Level 3 - Conditional Statements](screenshots/level-03.png)

### What I Learned

- Using `if` and `else` statements to implement conditional logic.
- Using `-f` to check whether a regular file exists.
- Executing different commands depending on the result of a condition.

---

## Level 4 - File Manipulation

### Objective

Create a script that copies all `.txt` files from the Arena directory into a new Backup directory.

![Level 4 - File Manipulation](screenshots/level-04.png)

### What I Learned

- Using `mkdir -p` to create a directory without returning an error if it already exists.
- Using the `*` wildcard to match multiple files.
- Automating basic file backup operations using Bash.

---

## Level 5 - Boss Battle: Combining Basics

### Objective

Combine previous scripting concepts to:

1. Create a directory called Battlefield.
2. Create three files: knight.txt, sorcerer.txt and rogue.txt.
3. Check whether knight.txt exists and move it into an Archive directory.
4. Display the contents of both directories.

![Level 5 - Boss Battle](screenshots/level-05.png)

### What I Learned

- Combining multiple Linux commands within a single script.
- Creating directories and multiple files automatically.
- Combining conditional statements with file manipulation.
- Using `ls` to verify the results of file operations.

---

## Level 6 - Argument Parsing

### Objective

Write a script that accepts a filename as a command-line argument and displays the number of lines in that file.

If no filename is provided, display an appropriate error message.

![Level 6 - Argument Parsing](screenshots/level-06.png)

### What I Learned

- Using `$1` to access command-line arguments.
- Using `-z` to check whether an argument is empty.
- Using `! -f` to check whether a regular file does not exist.
- Using `exit 1` to terminate a script when an error occurs.
- Using command substitution to capture command output.
- Using input redirection with `wc -l` to retrieve the line count without the filename.

### Additional Implementation

I added a second validation check to ensure that the supplied file exists before attempting to count its lines.

This prevents the script from continuing when an invalid filename is provided.

---

## Level 7 - File Sorting Script

### Objective

Write a script that finds all `.txt` files in a directory and displays them in ascending order of file size.

![Level 7 - File Sorting Script](screenshots/level-07.png)

### What I Learned

- Using variables to store directory paths.
- Validating directories before performing file operations.
- Using `find` to locate files matching specific criteria.
- Using `-exec` to execute commands on matching files.
- Using `ls -lh` to display human-readable file sizes.
- Using `sort -k 5,5 -h` to sort files by their displayed size.
- Using `awk` to extract the required columns from command output.
- Combining multiple commands through pipelines.

### Additional Implementation

I added directory validation to prevent the script from continuing if the specified directory does not exist.

I also used `awk` to display only the file size and filename, making the output easier to read.

---


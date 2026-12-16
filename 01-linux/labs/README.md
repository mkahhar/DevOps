# OverTheWire – Bandit

## Overview

As part of the Linux module at CoderCo DevOps Academy, I completed OverTheWire Bandit challenges from Level 0 through Level 15.

Bandit is a hands-on Linux wargame designed to develop command-line skills, problem-solving and security awareness.

## Skills Developed

- Remote server access using SSH
- Linux filesystem navigation
- File searching and identification
- Text filtering and processing
- Standard streams, redirection and pipes
- Encoding and decoding data
- File compression and archive extraction
- SSH key authentication and secure file transfer
- Network communication using Netcat and OpenSSL

## Table of Contents

- [Level 0 – SSH](#level-0--ssh)
- [Level 0 → 1 – Reading Files](#level-0--1--reading-files)
- [Level 1 → 2 – Dashed Filenames](#level-1--2--dashed-filenames)
- [Level 2 → 3 – Filenames with Spaces](#level-2--3--filenames-with-spaces)
- [Level 3 → 4 – Hidden Files](#level-3--4--hidden-files)
- [Level 4 → 5 – File Types](#level-4--5--file-types)
- [Level 5 → 6 – Searching by File Properties](#level-5--6--searching-by-file-properties)
- [Level 6 → 7 – File Ownership](#level-6--7--file-ownership)
- [Level 7 → 8 – Text Searching](#level-7--8--text-searching)
- [Level 8 → 9 – Unique Lines](#level-8--9--unique-lines)
- [Level 9 → 10 – Readable Strings](#level-9--10--readable-strings)
- [Level 10 → 11 – Base64](#level-10--11--base64)
- [Level 11 → 12 – ROT13](#level-11--12--rot13)
- [Level 12 → 13 – File Compression](#level-12--13--file-compression)
- [Level 13 → 14 – SSH Key Authentication](#level-13--14--ssh-key-authentication)
- [Level 14 → 15 – Netcat](#level-14--15--netcat)
- [Level 15 → 16 – OpenSSL](#level-15--16--openssl)

---

## Level 0 – SSH

### Objective

Connect to the Bandit server using SSH.

### Commands Used

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

### What I Learned

- Connecting to remote Linux servers.
- Specifying a username, hostname and SSH port.

---

## Level 0 → 1 – Reading Files

### Objective

Retrieve the password stored in a README file.

### Commands Used

```bash
ls
cat readme
```

### What I Learned

- Listing directory contents.
- Reading files using `cat`.

![Level 0 to 1 - Reading Files](screenshots/level-00-01.png)
---

## Level 1 → 2 – Dashed Filenames

### Objective

Read a file named `-`.

### Commands Used

```bash
cat ./-
```

### What I Learned

- Handling filenames that begin with a dash.
- Using `./` to explicitly reference a file in the current directory.

---

## Level 2 → 3 – Filenames with Spaces

### Objective

Read a file containing spaces and leading dashes in its filename.

### Commands Used

```bash
cat -- "--spaces in this filename--"
```

### What I Learned

- Using quotation marks to handle filenames containing spaces.
- Using `--` to indicate the end of command options.
- Escaping spaces using backslashes.

![Level 2 to 3 - Filenames with Spaces](screenshots/level-02-03.png)
---

## Level 3 → 4 – Hidden Files

### Objective

Locate and read a hidden file.

### Commands Used

```bash
pwd
ls
cd inhere/
ls -a
cat ...Hiding-From-You
```

### What I Learned

- Navigating the Linux filesystem.
- Using `ls -a` to display hidden files.
- Identifying filenames beginning with a dot.

![Level 3 to 4 - Hidden Files](screenshots/level-03-04.png)
---

## Level 4 → 5 – File Types

### Objective

Identify the only human-readable file within a directory.

### Commands Used

```bash
cd inhere/
ls
file ./*
cat ./-file07
```

### What I Learned

- Using `file` to identify file types.
- Using wildcards to examine multiple files.
- Identifying ASCII text among other data types.

![Level 4 to 5 - File Types](screenshots/level-04-05.png)
---

## Level 5 → 6 – Searching by File Properties

### Objective

Find a human-readable file that is 1033 bytes in size and is not executable.

### Commands Used

```bash
find -type f -size 1033c ! -executable
```

### What I Learned

- Searching for files using multiple conditions.
- `-type f` searches for regular files.
- `-size 1033c` matches files of 1033 bytes.
- `! -executable` excludes executable files.

![Level 5 to 6 - Searching by File Properties](screenshots/level-05-06.png)
---

## Level 6 → 7 – File Ownership

### Objective

Locate a file based on its owner, group and size.

### Commands Used

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

### What I Learned

- Searching across the entire filesystem.
- Filtering files by user and group ownership.
- Redirecting standard error to `/dev/null`.

### Challenges

The search generated permission-denied errors. Redirecting standard error allowed me to focus on the relevant results.

---

## Level 7 → 8 – Text Searching

### Objective

Find the password located next to the word `millionth`.

### Commands Used

```bash
grep millionth data.txt
```

### What I Learned

- Searching file contents using `grep`.
- Extracting relevant lines from large files.

![Level 7 to 8 - Text Searching](screenshots/level-07-08.png)
---

## Level 8 → 9 – Unique Lines

### Objective

Identify the line that appears only once in a file.

### Commands Used

```bash
sort data.txt | uniq -u
```

### What I Learned

- Sorting text using `sort`.
- Identifying non-repeated lines using `uniq -u`.
- Combining commands using pipes.

### Challenges

The `uniq` command only compares adjacent lines. Sorting the data first ensures identical lines are grouped together.

---

## Level 9 → 10 – Readable Strings

### Objective

Extract readable text containing equals signs from a file.

### Commands Used

```bash
strings data.txt | grep =
```

### What I Learned

- Extracting human-readable strings from binary data.
- Filtering command output using `grep`.

![Level 9 to 10 - Readable Strings](screenshots/level-09-10.png)
---

## Level 10 → 11 – Base64

### Objective

Decode a file containing Base64-encoded data.

### Commands Used

```bash
base64 -d data.txt
```

### What I Learned

- Encoding and decoding data using Base64.
- Understanding the difference between encoding and encryption.
- Using the `-d` flag to decode data.

![Level 10 to 11 - Base64](screenshots/level-10-11.png)
---

## Level 11 → 12 – ROT13

### Objective

Decode text encoded using ROT13.

### Commands Used

```bash
cat data.txt | tr 'a-zA-Z' 'n-za-mN-ZA-M'
```

### What I Learned

- Understanding ROT13 character substitution.
- Using `tr` to translate characters.
- Handling uppercase and lowercase letters.

![Level 11 to 12 - ROT13](screenshots/level-11-12.png)
---

## Level 12 → 13 – File Compression

### Objective

Retrieve a password from a hexdump of a repeatedly compressed file.

### Commands Used

Key commands used during the challenge:

```bash
mktemp -d
xxd -r data.txt
file
mv
gzip -d
bzip2 -d
tar -tf
tar -xf
```

### What I Learned

- Creating temporary directories using `mktemp`.
- Reversing hexdumps using `xxd -r`.
- Identifying compression formats using `file`.
- Decompressing gzip and bzip2 files.
- Listing and extracting TAR archives.
- Understanding the difference between compression and archiving.

### Challenges

The file had been compressed multiple times using different formats. Each stage required identifying the file type before applying the appropriate decompression or extraction command.

---

## Level 13 → 14 – SSH Key Authentication

### Objective

Access the next Bandit level using a private SSH key.

### Commands Used

Transfer the private key to my local machine:

```bash
scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private .
```

Restrict file permissions:

```bash
chmod 600 sshkey.private
```

Connect using the private key:

```bash
ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
```

### What I Learned

- SSH key-based authentication.
- Secure file transfers using SCP.
- Restricting access to sensitive files.
- Using `ssh -i` to specify a private key.
- The difference between SSH `-p` and SCP `-P`.

### Challenges

Direct login between levels through localhost was restricted. I resolved this by transferring the private key to my local machine and connecting remotely.

---

## Level 14 → 15 – Netcat

### Objective

Communicate with a service running on a specific network port using Netcat.

### Commands Used

```bash
nc localhost 30000
```

### What I Learned

- Communicating with network services using Netcat.
- Understanding localhost and network ports.
- Sending and receiving data through a network connection.

![Level 14 to 15 - Netcat](screenshots/level-14-15.png)
---

## Level 15 → 16 – OpenSSL

### Objective

Communicate with a service requiring SSL/TLS encryption.

### Commands Used

```bash
openssl s_client -connect localhost:30001
```

### What I Learned

- Establishing TLS-encrypted connections.
- Understanding the difference between Netcat and OpenSSL.
- Recognising self-signed certificates.
- Communicating securely with network services.

### Challenges

The service presented a self-signed certificate warning. I identified that this was expected within the Bandit testing environment and continued with the challenge.

---

## Reflection

Completing these challenges helped me develop confidence in using the Linux command line and combining commands to solve practical problems.

## Security

All passwords and private key contents have been excluded from this documentation.

# Git Revision Notes

## Overview

This module covers Git version control, repository management, branching, merging, collaboration, commit history management and security best practices.

Throughout this module, I developed an understanding of how Git is used by developers and DevOps engineers to manage code, collaborate effectively and maintain reliable version history.

## Table of Contents

1. [Git and Version Control](#1-git-and-version-control)
2. [Git Internal Architecture](#2-git-internal-architecture)
3. [Git Terminology](#3-git-terminology)
4. [The .git Directory](#4-the-git-directory)
5. [The Three Areas of Git](#5-the-three-areas-of-git)
6. [Git Configuration and SSH](#6-git-configuration-and-ssh)
7. [Repositories and Remote Operations](#7-repositories-and-remote-operations)
8. [Viewing History and Changes](#8-viewing-history-and-changes)
9. [Branching](#9-branching)
10. [Merging and Conflict Resolution](#10-merging-and-conflict-resolution)
11. [Rebase and Squashing](#11-rebase-and-squashing)
12. [Git Stash](#12-git-stash)
13. [Undoing Changes and Recovering Commits](#13-undoing-changes-and-recovering-commits)
14. [Forks and Pull Requests](#14-forks-and-pull-requests)
15. [Git Workflows and Collaboration](#15-git-workflows-and-collaboration)
16. [Git Security and Best Practices](#16-git-security-and-best-practices)
17. [Pre-Commit Hooks and Automation](#17-pre-commit-hooks-and-automation)

---

## 1. Git and Version Control

### Key Concepts

Git is an open-source distributed version control system created by Linus Torvalds in 2005.

Version control allows developers to:

- Track changes to files over time.
- Maintain a history of committed changes.
- Recover previous versions of a project.
- Collaborate with other developers.
- Experiment without affecting the main codebase.

### Centralised vs Distributed Version Control

| Centralised (CVS/SVN) | Distributed (Git) |
|---|---|
| History stored on a central server | Full clones contain local repository history |
| Central commits require server access | Local commits can be created offline |
| Relies on a central repository | Supports independent local development |
| Central server failure disrupts shared operations | Local development can continue offline |

### Git vs GitHub

- **Git:** A version control tool used to manage repositories and track changes.
- **GitHub:** A platform for hosting Git repositories, collaborating, reviewing code and automating workflows.

GitHub also provides features such as pull requests, issues and GitHub Actions.

---

## 2. Git Internal Architecture

### Key Concepts

Git stores snapshots of a project rather than simply tracking individual file changes.

Unchanged file contents can be reused instead of storing duplicate objects.

Git uses a key-value object store, where hashes identify stored objects.

### Git Object Types

| Object | Purpose |
|---|---|
| Blob | Stores file contents without the filename |
| Tree | Stores filenames, directory structure and object references |
| Commit | References a snapshot, parent commits and commit metadata |
| Annotated tag | Stores information about a named reference, commonly a release |

Git traditionally uses SHA-1 hashes to identify objects.

Identical file contents can share the same blob, even when the filenames are different.

### What I Learned

Understanding Git objects helped me understand how Git stores project history efficiently and how commits, trees and blobs relate to one another.

---

## 3. Git Terminology

| Term | Description |
|---|---|
| Repository | A project managed by Git, including its history |
| Commit | A saved snapshot of a project |
| Branch | A movable pointer to a commit |
| Remote | A named connection to another repository |
| Origin | The conventional name for a remote |
| Staging area | Prepared contents for the next commit |
| HEAD | Identifies the current branch or commit |
| Refs | Named references to Git objects |
| Object store | Storage location for Git objects |
| Tag | A named reference marking a particular version |

### Branches vs Tags

- A branch moves forward as new commits are created.
- A tag normally remains at a specific point in history.
- Tags are commonly used to identify software releases, such as `v1.0.0`.

### Commit Metadata

A commit contains:

- A reference to the project snapshot.
- A commit hash.
- Author and timestamp information.
- A commit message.
- References to parent commits, where applicable.

---

## 4. The .git Directory

The hidden `.git` directory contains the internal information Git needs to manage a repository.

```text
.git/
├── objects/
├── refs/
├── hooks/
├── config
├── HEAD
└── index
```

| Component | Purpose |
|---|---|
| objects/ | Stores Git objects |
| refs/ | Stores branch and tag references |
| hooks/ | Contains Git hook scripts |
| config | Repository-specific configuration |
| HEAD | Identifies the current branch or commit |
| index | Stores staging information |

### Commands

```bash
git init
ls -la
ls .git/
ls .git/hooks/
```

Deleting the `.git` directory from a standalone repository removes its local Git history and metadata.

---

## 5. The Three Areas of Git

### Key Concepts

Git separates editing, staging and committing into three areas.

```text
Working Directory
       |
    git add
       |
  Staging Area
       |
   git commit
       |
Local Repository
       |
    git push
       |
Remote Repository
```

- **Working directory:** Where files are created and modified.
- **Staging area:** Where changes are prepared for the next commit.
- **Local repository:** Where committed snapshots are stored.

### Essential Commands

```bash
git status
git add filename
git add .
git commit -m "Descriptive commit message"
git push
```

### Example

```bash
git status
git add system_monitor.sh
git commit -m "Improve system monitoring output"
git push
```

### File Operations

```bash
git rm script.sh
git mv old.sh new.sh
git restore script.sh
```

- `git rm` removes a tracked file and stages its removal.
- `git mv` renames a file and stages the change.
- `git restore` discards unstaged changes by default.

### What I Learned

Saving, staging, committing and pushing are separate actions.

Committing records changes locally, whereas pushing uploads commits to a remote repository.

---

## 6. Git Configuration and SSH

### Configure Git Identity

```bash
git --version

git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

Git uses this information to identify the author of commits.

### Generate an SSH Key

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/gitssh
```

- `-t` specifies the key type.
- `-C` adds an identifying comment.
- `-f` specifies the key filename and location.

### View Generated Keys

```bash
ls -l ~/.ssh
```

- `gitssh` - Private key.
- `gitssh.pub` - Public key.

Display the public key:

```bash
cat ~/.ssh/gitssh.pub
```

The public key can be added to GitHub under SSH and GPG keys.

### Verify SSH Authentication

```bash
ssh -T git@github.com
```

Test using a specific private key:

```bash
ssh -i ~/.ssh/gitssh -T git@github.com
```

### What I Learned

SSH provides secure authentication between a local machine and GitHub using a public and private key pair.

Private keys must never be shared or committed to a repository.

---

## 7. Repositories and Remote Operations

### Key Concepts

- A local repository is stored on your own machine.
- A remote repository is stored elsewhere, such as GitHub.
- Cloning creates a local copy of an existing repository.
- Pushing sends local commits to a remote repository.
- Pulling downloads and integrates remote changes.

### Commands

| Command | Purpose |
|---|---|
| `git init` | Initialise a repository |
| `git clone <url>` | Clone an existing repository |
| `git remote add origin <url>` | Connect to a remote repository |
| `git push -u origin main` | Push and configure upstream tracking |
| `git push` | Push local commits |
| `git pull` | Fetch and integrate remote changes |
| `git pull --rebase` | Fetch and replay local commits on the updated upstream branch |

### Example: Creating and Connecting a Repository

```bash
mkdir git-lab
cd git-lab

git init

echo "# Git Lab" > README.md

git add README.md
git commit -m "Initial commit"

git remote add origin git@github.com:username/git-labs.git

git push -u origin main
```

This example assumes the local branch is named `main` and the remote repository has already been created.

The `-u` flag establishes upstream tracking, allowing subsequent pushes using:

```bash
git push
```

---

## 8. Viewing History and Changes

### Key Concepts

Git history is useful for investigating configuration changes, troubleshooting issues and identifying problematic commits.

### Commands

| Command | Purpose |
|---|---|
| `git status` | Check the repository state |
| `git log` | View commit history |
| `git log --oneline` | Display compact commit history |
| `git log --oneline --graph` | Visualise commit history |
| `git log --oneline --graph --all` | Visualise history across branches and references |
| `git show <commit_hash>` | Inspect a specific commit |
| `git diff` | View unstaged changes |
| `git diff --staged` | View staged changes |
| `git blame filename` | Identify the commit responsible for each line |
| `git reflog` | View local reference movements |
| `git help <command>` | Access Git documentation |

### Example

```bash
git status
git diff
git add README.md
git diff --staged
git commit -m "Update documentation"
git log --oneline
```

### What I Learned

Reviewing changes before committing helps prevent mistakes and ensures that commits contain only the intended changes.

---

## 9. Branching

### Key Concepts

Branches provide separate lines of development, allowing developers to work on features, bug fixes and experiments without directly affecting the main branch.

A branch is a movable pointer that advances when new commits are created.

### Commands

| Command | Purpose |
|---|---|
| `git branch` | List local branches |
| `git branch dev` | Create a branch |
| `git checkout dev` | Switch to an existing branch |
| `git checkout -b dev` | Create and switch to a branch |
| `git switch dev` | Switch to an existing branch |
| `git switch -c dev` | Create and switch to a branch |
| `git branch -d dev` | Safely delete a merged local branch |

### Example

```bash
git switch -c feature/logging

git add monitor.sh
git commit -m "Add logging functionality"

git switch main
```

### Git Switch vs Git Checkout

`git switch` provides a clearer and more focused way of working with branches.

`git checkout` supports multiple operations, including switching branches and restoring files.

---

## 10. Merging and Conflict Resolution

### Key Concepts

Merging combines changes from one branch into another.

### Types of Merges

**Fast-forward merge**

- Occurs when the current branch is an ancestor of the incoming branch.
- Moves the branch pointer forward.
- Does not require a merge commit.

**Three-way merge**

- Occurs when branches have diverged.
- Combines changes using their common ancestor.
- Normally creates a merge commit.

### Merge Example

```bash
git switch main
git merge feature/logging
git branch -d feature/logging
```

### Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes.

For example, two branches may modify the same line differently.

Git identifies conflicting content using markers:

```text
<<<<<<< HEAD
Main branch change
=======
Feature branch change
>>>>>>> feature-1
```

### Conflict Resolution Workflow

1. Identify conflicting files using `git status`.
2. Review the conflicting changes.
3. Edit the files and retain the required content.
4. Remove the conflict markers.
5. Stage the resolved files.
6. Commit the merge.
7. Push the changes.

```bash
git status

# Edit and resolve the conflicting file

git add app.txt
git commit -m "Resolve merge conflict"
git push
```

### What I Learned

Merge conflicts require manual intervention when Git cannot determine which changes should be retained.

---

## 11. Rebase and Squashing

### Rebase vs Merge

| Merge | Rebase |
|---|---|
| Preserves existing commit history | Rewrites replayed commits |
| Can create a merge commit | Produces a linear history |
| Suitable for shared branches | Suitable for private feature branches |

### Rebase Example

```bash
git switch feature/logging
git rebase main
```

This replays the feature branch commits on top of main.

### Pull with Rebase

```bash
git pull --rebase
```

Fetches remote changes and replays local commits on top of the updated upstream branch.

### Interactive Rebase and Squashing

Squashing combines multiple commits into a single meaningful commit.

```bash
git rebase -i HEAD~3
```

Example interactive rebase:

```text
pick   a61c789 feat: add first line
squash b72b456 feat: add second line
squash c83a123 feat: add third line
```

- `pick` retains a commit.
- `squash` combines a commit with the previous one.

Verify the updated history:

```bash
git log --oneline
```

### What I Learned

Interactive rebase can be used to clean up commit history before merging a feature branch.

Rebasing creates new commit hashes, so shared branches should not be rebased without coordination.

---

## 12. Git Stash

### Key Concepts

Git stash temporarily saves unfinished changes without requiring a commit.

This is useful when switching branches, fixing urgent issues or putting incomplete work aside.

By default, stash saves staged and unstaged changes to tracked files.

### Commands

| Command | Purpose |
|---|---|
| `git stash` | Temporarily save changes |
| `git stash push -m "message"` | Save changes with a description |
| `git stash list` | List saved stashes |
| `git stash apply` | Restore changes and retain the stash |
| `git stash pop` | Restore changes and remove the stash if successful |
| `git stash clear` | Remove all saved stashes |

### Example Workflow

```bash
git stash push -m "WIP: logging feature"

git switch main

# Complete urgent work and commit changes

git switch feature/logging

git stash list
git stash pop
```

### What I Learned

Git stash allows me to temporarily pause unfinished work and return to it later without creating unnecessary commits.

---

## 13. Undoing Changes and Recovering Commits

### Git Restore

Discard unstaged changes:

```bash
git restore undo.txt
```

Unstage a file while retaining its changes:

```bash
git restore --staged undo.txt
```

### Git Reset

Git reset moves the current branch pointer to a selected commit.

| Reset Type | Branch Moves Back | Changes Staged | Working Changes Retained |
|---|---|---|---|
| Soft | Yes | Yes | Yes |
| Mixed | Yes | No | Yes |
| Hard | Yes | No | No |

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

These are alternative methods for undoing the latest local commit.

- `HEAD` refers to the current commit.
- `HEAD~1` refers to its first parent.
- `HEAD~2` follows the first-parent history back two commits.

A hard reset can permanently discard uncommitted changes to tracked files.

### Git Revert

Creates a new commit that reverses the changes introduced by an earlier commit.

```bash
git revert HEAD
git push
```

Revert preserves the original commit history, making it suitable for shared branches.

### Git Cherry-Pick

Applies changes from a specific commit without merging an entire branch.

```bash
git switch main
git cherry-pick <commit_hash>
```

Useful for applying individual bug fixes and hotfixes.

### Git Amend

Modifies the most recent commit.

```bash
git add meta.txt
git commit --amend
```

Useful for:

- Correcting a commit message.
- Adding forgotten files.
- Including additional staged changes.

Amending rewrites the latest commit and creates a new commit hash.

### Recovering Commits

```bash
git log --oneline
git reflog
```

Git reflog can help locate commits following accidental resets, branch deletions or rebases.

### Summary

| Situation | Command |
|---|---|
| Discard unstaged changes | `git restore filename` |
| Unstage a file | `git restore --staged filename` |
| Undo a local commit and keep changes staged | `git reset --soft HEAD~1` |
| Undo a local commit and unstage changes | `git reset --mixed HEAD~1` |
| Undo a local commit and discard tracked changes | `git reset --hard HEAD~1` |
| Undo a shared commit safely | `git revert <commit_hash>` |
| Modify the latest commit | `git commit --amend` |
| Apply a specific commit | `git cherry-pick <commit_hash>` |
| Locate potentially lost commits | `git reflog` |

### What I Learned

Choosing the correct recovery command depends on whether changes are unstaged, staged, committed locally or already shared with other developers.

---

## 14. Forks and Pull Requests

### Key Concepts

| Term | Purpose |
|---|---|
| Fork | Create a personal copy of a repository on GitHub |
| Clone | Download a repository to a local machine |
| Branch | Create a separate line of development |
| Pull request | Propose merging changes into a target branch |

### Forking Workflow

```text
Fork Repository
       |
Clone Repository
       |
Create Feature Branch
       |
Make and Commit Changes
       |
Push to Fork
       |
Open Pull Request
       |
Review and Merge
```

### Pull Requests

Pull requests allow team members to:

- Review code changes.
- Leave comments and feedback.
- Request improvements.
- Approve changes.
- Merge approved changes.

On GitLab, pull requests are known as merge requests.

### What I Learned

Forks and pull requests allow developers to contribute to repositories without requiring direct write access to the original project.

---

## 15. Git Workflows and Collaboration

### Typical Team Workflow

1. Pull the latest changes from main.
2. Create a feature branch.
3. Make changes locally.
4. Stage and commit changes.
5. Push the feature branch.
6. Open a pull request.
7. Review and resolve conflicts.
8. Merge approved changes.
9. Delete the completed feature branch.

### Example

```bash
git switch main
git pull

git switch -c feature/add-about-page

echo "This is the about page" > about.md

git add about.md
git commit -m "Add about page"

git push -u origin feature/add-about-page
```

The feature branch can then be reviewed and merged through a pull request on GitHub.

### Trunk-Based Development

Trunk-based development involves integrating small changes into the main branch frequently, either directly or through short-lived branches.

It relies on:

- Automated CI pipelines.
- Strong test coverage.
- Code quality checks.
- Small and frequent changes.

Benefits include faster delivery, frequent releases and reduced merge complexity.

### Collaboration Practices

- Use feature branches to isolate changes.
- Assign reviewers to pull requests.
- Resolve conflicts before merging.
- Keep commits focused and meaningful.
- Regularly synchronise with the remote repository.
- Use issues and project management tools to organise work.

---

## 16. Git Security and Best Practices

### The .gitignore File

The `.gitignore` file defines which untracked files and directories Git should ignore.

Example:

```gitignore
.env
*.log
node_modules/
.DS_Store
```

Track and share the ignore configuration:

```bash
git add .gitignore
git commit -m "Add gitignore configuration"
git push
```

Adding an already tracked file to `.gitignore` does not automatically stop Git from tracking it.

### Secrets Management

Never commit:

- Passwords.
- API keys.
- AWS access keys.
- Authentication tokens.
- SSH private keys.
- Environment files containing credentials.

Security tools covered include:

- Git Secrets.
- TruffleHog.
- Pre-commit hooks.

### Responding to Exposed Secrets

1. Revoke the exposed credentials.
2. Generate replacement credentials.
3. Remove the secret from the affected files.
4. Clean the Git history where necessary.

History-cleaning tools include:

- `git filter-repo`
- BFG Repo-Cleaner

Deleting a secret from the latest version of a file does not remove it from previous commits.

### Commit Hygiene

- Write clear and descriptive commit messages.
- Keep each commit focused on one logical change.
- Review staged changes before committing.
- Squash unnecessary work-in-progress commits where appropriate.
- Avoid force pushing to shared branches.
- Review changes before merging into main.

### Example Commit Messages

```text
feat: add system monitoring script
fix: resolve backup directory validation
docs: update Linux revision notes
```

### What I Learned

Good Git practices improve collaboration, maintainability, security and the ability to troubleshoot or roll back changes.

---

## 17. Pre-Commit Hooks and Automation

### Key Concepts

Git hooks are scripts that run automatically when specific Git events occur.

| Hook | Purpose |
|---|---|
| pre-commit | Runs before a commit |
| post-commit | Runs after a commit |
| pre-push | Runs before a push |

Pre-commit checks help identify formatting issues, invalid configuration files, large files and potentially exposed secrets.

### Installation

```bash
sudo apt install pre-commit

pre-commit --version

ls .git/hooks/
```

### Example Configuration

Create a file named `.pre-commit-config.yaml` in the repository root.

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: check-yaml
      - id: check-json
      - id: check-added-large-files
      - id: detect-private-key
```

### Install the Hooks

```bash
pre-commit install
```

### Commit the Configuration

```bash
git add .pre-commit-config.yaml
git commit -m "Configure pre-commit hooks"
git push
```

If a hook automatically modifies a file, the corrected file must be staged before attempting the commit again.

The configuration can be shared through GitHub, but each developer must install the hooks in their own local repository.

### Additional Automation Tools

- Husky - Git hook management for JavaScript projects.
- TFLint - Terraform linting.
- tfsec - Terraform security scanning.

### What I Learned

Automated checks help identify issues before changes enter a repository.

These checks can also be integrated into CI/CD pipelines to maintain code quality and security.

---

## Reflection

This module helped me understand not only how to use Git commands, but also how Git works internally and why version control is essential in DevOps.

I have applied Git to this DevOps learning repository by organising my documentation, staging changes, reviewing commits and pushing my work to GitHub.

These skills provide a foundation for working with infrastructure as code, CI/CD pipelines, configuration management and collaborative software development.


[Back to Git Module](../README.md)
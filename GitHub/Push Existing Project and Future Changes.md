# GitHub - Push Existing Project and Future Changes

**Purpose:** This document explains how to upload an existing project to a new GitHub repository and how to push future code changes.

---

# Scenario 1: Push an Existing Local Project to a New GitHub Repository

## Prerequisites

- A GitHub account.
- A repository already created on GitHub (empty repository).
- Git installed on your computer.
- Git Bash installed.

---

## Step 1: Open Git Bash

Navigate to your project folder.

Example:

```
cd "D:\Projects\MyProject"
```

Verify you're in the correct folder:

```
pwd
```

---

## Step 2: Initialize Git (Skip if already initialized)

Check whether the folder is already a Git repository:

```
git status
```

If you receive:

```
fatal: not a git repository
```

Initialize Git:

```
git init
```

---

## Step 3: Add All Files

```
git add .
```

This stages all files for commit.

---

## Step 4: Commit the Files

```
git commit -m "Initial commit"
```

---

## Step 5: Add the GitHub Repository

Copy the repository URL from GitHub.

Example:

```
https://github.com/username/MyProject.git
```

Add it as the remote:

```
git remote add origin https://github.com/username/MyProject.git
```

---

## Step 6: Push to GitHub

Rename the branch to `main` (if needed):

```
git branch -M main
```

Push the project:

```
git push -u origin main
```

The `-u` option sets the upstream branch so future pushes require only `git push`.

---

## Verify the Remote Repository

```
git remote -v
```

Example:

```
origin  https://github.com/username/MyProject.git (fetch)
origin  https://github.com/username/MyProject.git (push)
```

---

# Scenario 2: Push Future Changes to the Same Repository

Whenever you modify your project:

## Step 1: Check Modified Files

```
git status
```

---

## Step 2: Stage Changes

To stage all files:

```
git add .
```

Or stage a single file:

```
git add Program.cs
```

---

## Step 3: Commit

```
git commit -m "Updated login module"
```

Use a meaningful commit message.

Examples:

```
git commit -m "Fixed login issue"
```

```
git commit -m "Added employee search"
```

```
git commit -m "Updated README"
```

---

## Step 4: Push

```
git push
```

Since the upstream branch is already configured, `git push` is sufficient.

---

# Daily Git Workflow

Every time you finish coding:

```
git status
git add .
git commit -m "Describe your changes"
git push
```
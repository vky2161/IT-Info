# Useful Git Commands

## Check Repository Status

```
git status
```

Displays the current state of your working directory.

---

## View Commit History

```
git log
```

Compact view:

```
git log --oneline
```

---

## Check Current Branch

```
git branch
```

---

## List All Branches

```
git branch -a
```

---

## Switch Branch

```
git checkout branch-name
```

Or (newer syntax):

```
git switch branch-name
```

---

## Create a New Branch

```
git checkout -b feature-branch
```

Or:

```
git switch -c feature-branch
```

---

## View Remote Repository

```
git remote -v
```

Example:

```
origin  https://github.com/username/MyProject.git (fetch)
origin  https://github.com/username/MyProject.git (push)
```

---

## Add a Remote Repository

```
git remote add origin https://github.com/username/MyProject.git
```

---

## Change the Remote Repository

```
git remote set-url origin https://github.com/username/NewProject.git
```

---

## Remove a Remote Repository

```
git remote remove origin
```

---

## Download Latest Changes

```
git pull
```

---

## Upload Changes

```
git push
```

---

## Clone an Existing Repository

```
git clone https://github.com/username/Repository.git
```

---

## Show Differences

```
git diff
```

---

## Remove a File from Git Tracking

```
git rm filename
```

---

## Rename a File

```
git mv oldname.txt newname.txt
```

---

## Undo Changes to a File

```
git restore filename
```

---

## Unstage a File

```
git restore --staged filename
```

---


# Git Command Cheat Sheet

|Task|Command|
|---|---|
|Initialize Git|`git init`|
|Check Status|`git status`|
|Add All Files|`git add .`|
|Add Specific File|`git add filename`|
|Commit Changes|`git commit -m "message"`|
|Push Changes|`git push`|
|Pull Changes|`git pull`|
|Clone Repository|`git clone <repo-url>`|
|Show Commit History|`git log --oneline`|
|Check Branch|`git branch`|
|Switch Branch|`git switch branch-name`|
|Create Branch|`git switch -c new-branch`|
|Show Remote|`git remote -v`|
|Change Remote URL|`git remote set-url origin <repo-url>`|
|Remove Remote|`git remote remove origin`|

---

# Quick Reference

### First-Time Push

```
cd "ProjectFolder"
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/Repository.git
git branch -M main
git push -u origin main
```

---

### Future Pushes

```
git status
git add .
git commit -m "Updated project"
git push
```
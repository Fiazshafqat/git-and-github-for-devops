# git-and-github-for-devops

This document is a structured learning guide covering Git & GitHub concepts with definitions, explanations, and practical commands. Ideal for beginners and intermediate learners.

---

# 1. Git vs GitHub

## 📌 Git

Git is a **distributed version control system** used to track changes in source code locally.

### Example:

* Track file changes
* Revert to previous versions

## 📌 GitHub

GitHub is a **cloud-based platform** used to host Git repositories and enable collaboration.

### Example:

* Share code with team
* Create Pull Requests

---

# 2. Git Configuration

Used to set up user identity for commits.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Check config:

```bash
git config --list
```

---

# 3. Initialize Git Repository

Create a new Git repository in a project folder.

```bash
git init
```

### Output:

```
Initialized empty Git repository in /project/.git/
```

---

# 4. Basic Git Commands

| Command             | Description                    |
| ------------------- | ------------------------------ |
| git status          | Check working directory status |
| git add .           | Add all files to staging area  |
| git commit -m "msg" | Save changes                   |

### Example:

```bash
git add .
git commit -m "first commit"
```

### Output:

```
[main (root-commit) abc123] first commit
```

---

# 5. Remote Repository Commands

## Add Remote

```bash
git remote add origin <repo-url>
```

## Push Code

```bash
git push origin main
```

## Pull Updates

```bash
git pull origin main
```

## Fetch Only

```bash
git fetch
```

## Clone Repository

```bash
git clone <repo-url>
```

---

# 6. Git Log

View commit history.

```bash
git log
```

### One-line format:

```bash
git log --oneline
```

### Example Output:

```
abc123 Fix login bug
def456 Add homepage
```

---

# 7. Branching & Merging

## Create Branch

```bash
git branch feature
```

## Switch Branch

```bash
git checkout feature
```

## Create + Switch

```bash
git checkout -b feature
```

## Merge Branch

```bash
git merge feature
```

---

# 8. Merge Conflict

Occurs when two branches modify same file line.

### Steps to resolve:

1. Open file
2. Fix conflict manually
3. Remove conflict markers
4. Commit changes

```bash
git add .
git commit -m "resolve merge conflict"
```

---

# 9. Git Reset & Revert

## Reset (Undo commits)

### Soft (keep changes staged)

```bash
git reset --soft HEAD~1
```

### Mixed (default)

```bash
git reset --mixed HEAD~1
```

### Hard (delete everything)

```bash
git reset --hard HEAD~1
```

## Revert (safe undo)

```bash
git revert <commit-id>
```

---

# 10. Commit Amend

Modify last commit.

```bash
git commit --amend -m "updated message"
```

---

# 11. Cherry Pick

Apply specific commit from another branch.

```bash
git cherry-pick <commit-id>
```

---

# 12. Rebase Interactive

Modify commit history.

```bash
git rebase -i HEAD~3
```

### Options:

* pick → keep commit
* squash → merge commits
* drop → remove commit
* reorder → change order

---

# 13. Git Stash

Temporarily save changes.

```bash
git stash
```

## Commands:

```bash
git stash list
git stash apply
git stash pop
git stash drop
git stash clear
```

---

# 14. Git Diff

Show changes.

```bash
git diff
git diff file.txt
```

---

# 15. Git Ignore

Used to ignore files from tracking.

### Example `.gitignore`

```
node_modules/
.env
*.log
.DS_Store
```

---

# 16. Pull Request (PR) Flow

1. Create branch
2. Commit changes
3. Push branch
4. Open PR on GitHub
5. Code review
6. Merge PR
7. Delete branch

---

# 17. Git Hooks

Automate tasks before commit/push.

### Location:

```
.git/hooks/
```

### Example:

* pre-commit
* pre-push

---

# 18. Git Bisect

Find bug commit using binary search.

```bash
git bisect start
git bisect bad
git bisect good <commit-id>
```

---


# ⭐ Best Practices

* Use meaningful commit messages
* Use branches for features
* Pull before push
* Keep `.gitignore` updated
* Avoid pushing directly to main

---

# 🎯 End Goal

Master Git to confidently manage code, collaborate in teams, and contribute to real-world projects efficiently.


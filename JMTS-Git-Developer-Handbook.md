# JMTS Git Developer Handbook

**Project:** Job Management Tracking System (JMTS)

**Version:** 1.0

**Last Updated:** July 2026

---

# Table of Contents

1. Introduction
2. JMTS Git Philosophy
3. Repository Structure
4. Git Fundamentals
5. Understanding HEAD
6. Branches
7. Tags
8. Branches vs Tags
9. Release Management
10. GitHub Workflow
11. Daily Development Workflow
12. Pull Requests
13. Merge Conflicts
14. Detached HEAD
15. Stashing Work
16. Recovering Lost Work
17. Common Commands
18. NetBeans Git Notes
19. Troubleshooting
20. Best Practices

---

# 1. Introduction

Git is the version control system used for all JMTS development.

This handbook documents the standard Git workflow used by DP Bennett & Associates Ltd.

It also records lessons learned during actual JMTS development so that future developers avoid common mistakes.

---

# 2. JMTS Git Philosophy

The objectives are:

- Never lose code.
- Keep history clean.
- Keep releases reproducible.
- Make collaboration easy.
- Ensure every production release can be recreated exactly.

---

# 3. Repository Structure

Typical repositories include:

- business-entity-library (BEL)
- system-management-library (SMLib)
- system-management (SM)
- job-management-tracking-system (JMTS)
- Human Resource Management
- Financial Management
- Customer Management
- Reporting
- etc.

Each repository follows the same Git workflow.

---

# 4. Git Fundamentals

Git stores snapshots.

Each commit points to a complete project state.

```
Working Directory
        ↓
      git add
        ↓
   Staging Area
        ↓
   git commit
        ↓
 Repository
```

---

# 5. Understanding HEAD

HEAD is simply:

> "The commit you currently have checked out."

Normally:

```
HEAD
  ↓
master
  ↓
latest commit
```

Detached HEAD:

```
HEAD
  ↓
commit
```

In detached HEAD you are **not on any branch**.

Commits made here can become difficult to locate.

---

# 6. Branches

Branches are movable pointers.

Example:

```
master

v5.9.0

v6.0.0

feature/report-redesign
```

Switch branches:

```bash
git switch master
```

Older Git:

```bash
git checkout master
```

---

# 7. Tags

Tags mark releases.

Example:

```
v5.9.0
v6.0.0
```

Unlike branches, tags never move.

They identify a specific release forever.

---

# 8. Branches vs Tags

| Branch | Tag |
|---------|-----|
| Moves | Fixed |
| Used for development | Used for releases |
| New commits advance it | Never changes |

Never develop on a tag.

---

# 9. Release Management

Typical workflow:

```
master
    │
    ├─────────────► v6.0.0 branch
                        │
                        │
                  bug fixes
                        │
                     release
                        │
                tag v6.0.0
```

The release tag permanently identifies the shipped version.

---

# 10. GitHub Workflow

Typical workflow:

```
Create Branch

↓

Develop

↓

Commit

↓

Push

↓

Pull Request

↓

Code Review

↓

Merge

```

---

# 11. Daily Development Workflow

```
git switch master

git pull

git switch feature-xyz

...develop...

git add .

git commit

git push
```

---

# 12. Pull Requests

A Pull Request requests GitHub to merge one branch into another.

Always review:

- Files changed
- Conflicts
- CI results

---

# 13. Merge Conflicts

GitHub may ask:

Accept Current

Accept Incoming

Accept Both

Meaning:

Current = your branch

Incoming = branch being merged

Both = combine both versions

Always review manually.

---

# 14. Detached HEAD

Symptoms:

```
HEAD detached at ef9ebbb3
```

or NetBeans displays:

```
Detached HEAD State
```

This usually occurs after:

- Checking out a tag
- Checking out a commit

Do **not** commit immediately.

Instead:

```
git stash -u

git switch desired-branch

git stash pop --index
```

---

# 15. Stashing Work

Save work temporarily.

```
git stash -u
```

Restore:

```
git stash pop
```

List stashes:

```
git stash list
```

---

# 16. Recovering Lost Work

Git almost never loses commits.

Useful commands:

```
git reflog

git log

git fsck

git stash list
```

If a commit seems lost:

```
git reflog
```

is usually enough to recover it.

---

# 17. Common Commands

Status

```
git status
```

Branches

```
git branch
```

Remote branches

```
git branch -a
```

Switch branch

```
git switch master
```

Create branch

```
git switch -c feature
```

Fetch

```
git fetch
```

Pull

```
git pull
```

Push

```
git push
```

Log

```
git log --oneline --decorate --graph
```

---

# 18. NetBeans Git Notes

NetBeans integrates well with Git but has some quirks.

### Detached HEAD

If NetBeans reports:

```
Detached HEAD State
```

Do **not** commit.

Open Git Bash and verify:

```
git status
```

### Branch/Tag Confusion

NetBeans may check out a tag instead of a branch if they share the same name.

Example:

```
Branch:

v5.9.0

Tag:

v5.9.0
```

This results in a detached HEAD.

Always verify:

```
git status
```

before committing.

---

# 19. Troubleshooting

## "You are not on a branch"

Run:

```
git status
```

Switch back:

```
git switch master
```

---

## Detached HEAD

```
git stash -u

git switch master

git stash pop
```

---

## Branch and Tag have same name

Check:

```
git branch

git tag
```

Avoid checking out the tag accidentally.

---

## Push rejected

Fetch first.

```
git fetch

git pull

git push
```

---

## Merge conflicts

Use:

```
git mergetool
```

or GitHub conflict editor.

---

# 20. Best Practices

✔ Commit often

✔ Push frequently

✔ Write meaningful commit messages

✔ Tag every production release

✔ Never force push to shared branches

✔ Never develop on tags

✔ Verify branch before committing

✔ Run:

```
git status
```

frequently.

Git status is your friend.

---

# Appendix A – Useful Aliases

Example:

```
git config --global alias.st status

git config --global alias.co switch

git config --global alias.br branch

git config --global alias.lg "log --graph --oneline --decorate --all"
```

---

# Appendix B – Lessons Learned During JMTS Development

### Lesson 1

A branch and tag named **v5.9.0** caused NetBeans to check out the tag, producing a detached HEAD.

Always verify:

```
git status
```

before committing.

---

### Lesson 2

A branch and tag named **v6.0.0** created ambiguity during checkout.

When branches and tags share names, use explicit Git commands and verify the current branch before making changes.

---

### Lesson 3

When replacing the default branch, update GitHub's default branch before deleting the old one.

---

### Lesson 4

Git almost never loses committed work.

When in doubt:

```
git reflog
```

should be the first recovery tool used.
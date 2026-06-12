# Advanced Git Commands Guide

This guide covers essential advanced Git commands that help manage complex workflows, undo changes, and handle commits efficiently.

---

## Table of Contents
1. [git stash](#git-stash)
2. [git cherry-pick](#git-cherry-pick)
3. [git revert](#git-revert)
4. [git reset](#git-reset)

---

## git stash

**Purpose:** Temporarily save changes without committing them, allowing you to switch branches or clean your working directory.

### Basic Usage

```bash
# Stash all uncommitted changes (staged and unstaged)
git stash

# Stash with a descriptive message
git stash save "WIP: feature implementation"
# or with newer Git versions:
git stash push -m "WIP: feature implementation"

# Stash only unstaged changes (leave staged changes)
git stash push --keep-index

# Stash untracked files as well
git stash push -u
# or
git stash push --include-untracked

# List all stashes
git stash list

# View the changes in a specific stash
git stash show stash@{0}
# or with detailed diff
git stash show -p stash@{0}

# Apply the most recent stash (keeps it in the stash list)
git stash apply

# Apply a specific stash
git stash apply stash@{1}

# Pop the most recent stash (removes it from the stash list)
git stash pop

# Delete a specific stash
git stash drop stash@{0}

# Delete all stashes
git stash clear
```

### Real-World Examples

**Scenario 1: Switching branches without committing**
```bash
# You're working on feature-x but need to fix a bug in main
git status
# On branch feature-x
# Changes not staged for commit:
#   modified: src/app.js

git stash
git checkout main
git checkout -b hotfix/critical-bug
# ... make fixes and commit ...
git checkout feature-x
git stash pop
# Continue working on feature-x
```

**Scenario 2: Saving partial work with untracked files**
```bash
# You have uncommitted changes and new files
git stash push -u -m "Incomplete refactor with new utilities"
git stash list
# stash@{0}: On feature-y: Incomplete refactor with new utilities

# Later, restore everything
git stash pop stash@{0}
```

---

## git cherry-pick

**Purpose:** Apply specific commits from one branch to another without merging the entire branch.

### Basic Usage

```bash
# Apply a single commit to the current branch
git cherry-pick <commit-hash>

# Apply multiple commits in sequence
git cherry-pick <commit-hash-1> <commit-hash-2> <commit-hash-3>

# Apply a range of commits
git cherry-pick <start-commit>..<end-commit>
# Note: This excludes start-commit, includes end-commit

# Apply a range including the start commit
git cherry-pick <start-commit>^..<end-commit>

# Continue after resolving conflicts
git cherry-pick --continue

# Abort the cherry-pick process
git cherry-pick --abort

# Skip the current commit during cherry-pick
git cherry-pick --skip
```

### Real-World Examples

**Scenario 1: Apply a hotfix from main to a feature branch**
```bash
# On main branch
git log --oneline
# a1b2c3d Fix critical security issue
# e4f5g6h Update documentation
# ...

# Switch to feature branch that also needs the security fix
git checkout feature/user-auth

# Apply just the security fix
git cherry-pick a1b2c3d
# [feature/user-auth 9x8y7z6] Fix critical security issue
# 1 file changed, 5 insertions(+)
```

**Scenario 2: Backport multiple commits to a release branch**
```bash
# On develop: commits from a1b2c3d to e4f5g6h contain bug fixes
git checkout release/v1.2.0

git cherry-pick a1b2c3d..e4f5g6h
# Successfully cherry-picked 3 commits

# If there's a conflict:
# ... resolve conflicts manually ...
git add <resolved-files>
git cherry-pick --continue
```

**Scenario 3: Apply specific commits in a different order**
```bash
# You only want specific commits from a branch
git cherry-pick abc1234 def5678 ghi9012

# Each commit is applied in sequence
# [current-branch abc1234_hash] Commit message 1
# [current-branch def5678_hash] Commit message 2
# [current-branch ghi9012_hash] Commit message 3
```

---

## git revert

**Purpose:** Create a new commit that undoes the changes from a previous commit. Safe for shared/public branches.

### Basic Usage

```bash
# Revert the most recent commit
git revert HEAD

# Revert a specific commit
git revert <commit-hash>

# Revert multiple commits (most recent to oldest)
git revert HEAD~2..HEAD
# or
git revert <old-commit>..<new-commit>

# Revert without opening an editor (auto-commit)
git revert --no-edit <commit-hash>

# Revert but don't commit (leaves changes staged)
git revert --no-commit <commit-hash>

# Abort the revert process
git revert --abort
```

### Real-World Examples

**Scenario 1: Revert a problematic commit in a shared branch**
```bash
# Someone committed code that broke the build
git log --oneline
# x9y8z7w6 Add new feature (broke build)
# a1b2c3d4 Stable version

# Revert the problematic commit
git revert --no-edit x9y8z7w6
# [main a2b3c4d5] Revert "Add new feature"
# 1 file changed, 5 deletions(-)

# The build is now fixed, and history shows what happened
```

**Scenario 2: Revert multiple recent commits**
```bash
# Last 3 commits introduced issues
git log --oneline
# 3d2c1b1a Bug fix (turned out to be incomplete)
# 2c1b0a09 Feature implementation
# 1b0a9f08 Initial commit

# Revert the last two commits (creates two new revert commits)
git revert --no-edit HEAD~1..HEAD
# [main 9f8e7d6c] Revert "Feature implementation"
# [main 8e7d6c5b] Revert "Bug fix"
```

**Scenario 3: Revert but stage changes for manual review**
```bash
# Revert a commit but review the changes before committing
git revert --no-commit abc1234

git status
# On branch main
# Changes to be committed:
#   modified: config.js
#   deleted: old-api.js

# Review the changes
git diff --cached

# If satisfied, commit the revert
git commit -m "Revert problematic changes"

# Or abort if you change your mind
git revert --abort
```

---

## git reset

**Purpose:** Move the HEAD pointer and optionally unstage or discard changes. Use with caution on shared branches.

### Basic Usage

```bash
# Soft reset: moves HEAD but keeps changes staged
git reset --soft HEAD~1
# Changes are ready to commit, just with a different message

# Mixed reset (default): moves HEAD and unstages changes but keeps them in working directory
git reset --mixed HEAD~1
# or simply:
git reset HEAD~1

# Hard reset: moves HEAD and discards all changes
git reset --hard HEAD~1

# Reset to a specific commit
git reset --hard <commit-hash>

# Unstage a specific file
git reset HEAD <file>

# Reset all changes in the working directory (keep commits)
git reset --hard

# Show what would be removed (dry-run)
git clean -fd --dry-run
```

### Understanding Reset Modes

| Mode | HEAD | Staging Area | Working Directory |
|------|------|--------------|-------------------|
| `--soft` | ✓ | ✗ | ✗ |
| `--mixed` (default) | ✓ | ✓ | ✗ |
| `--hard` | ✓ | ✓ | ✓ |

### Real-World Examples

**Scenario 1: Undo the last commit but keep changes**
```bash
# You just committed but want to amend the message or add more changes
git log --oneline
# a1b2c3d Accidental commit

# Soft reset to undo the commit but keep changes staged
git reset --soft HEAD~1

git status
# On branch main
# Changes to be committed:
#   modified: file1.js
#   new file: file2.js

# Make additional changes or edit
git add more-changes.js
git commit -m "Proper commit with correct message"
```

**Scenario 2: Unstage files without losing changes**
```bash
# You staged too many files
git status
# On branch develop
# Changes to be committed:
#   modified: important.js
#   modified: debug-file.js (don't want this)

# Unstage the debug file
git reset HEAD debug-file.js

git status
# Changes to be committed:
#   modified: important.js
# Changes not staged for commit:
#   modified: debug-file.js
```

**Scenario 3: Discard all local changes (hard reset)**
```bash
# You made mistakes and want to start over from the last commit
git status
# On branch feature-x
# Changes not staged for commit:
#   modified: broken.js
#   deleted: important.js
#   new file: garbage.js

# Discard everything
git reset --hard

git status
# On branch feature-x
# nothing to commit, working tree clean
```

**Scenario 4: Go back to a previous commit entirely**
```bash
# You want to undo the last 5 commits
git log --oneline
# 5e4d3c2b Latest commit (bad)
# ...
# 1a0b9c8d Commit from 5 commits ago (good)

# Hard reset to the good commit
git reset --hard 1a0b9c8d

# All commits after that point are gone from the current branch
# (They still exist in reflog if you need to recover them)
```

---

## Comparison: When to Use Each Command

| Command | Use Case | Modifies History | Shared Branches |
|---------|----------|------------------|-----------------|
| `stash` | Temporarily save work | No | ✓ Safe |
| `cherry-pick` | Apply specific commits | No (creates new commits) | ✓ Safe |
| `revert` | Undo committed changes | Yes (new commits) | ✓ Safe |
| `reset` | Remove/modify commits | Yes (destructive) | ✗ Risky |

---

## Safety Tips

1. **Always backup before hard operations:**
   ```bash
   git reflog  # Check recent operations
   git log --oneline  # Know your commit hashes
   ```

2. **Use `--dry-run` when available:**
   ```bash
   git clean -fd --dry-run  # Preview what will be deleted
   ```

3. **Avoid `reset --hard` on shared branches:**
   - Use `revert` instead
   - If you must reset, force-push carefully: `git push --force-with-lease`

4. **Test cherry-pick with `--no-commit` first:**
   ```bash
   git cherry-pick --no-commit <hash>
   # Review changes, then commit or abort
   ```

5. **Recover from mistakes:**
   ```bash
   git reflog  # Shows all HEAD movements
   git reset --hard <old-sha>  # Go back to any point
   ```

---

## Practice Scenario

```bash
# Start with a clean repository
git init practice-repo && cd practice-repo

# Create initial commits
echo "v1" > file.txt && git add . && git commit -m "Initial commit"
echo "v2" > file.txt && git add . && git commit -m "Update v2"
echo "v3" > file.txt && git add . && git commit -m "Update v3"

# Create a feature branch
git checkout -b feature-x
echo "feature" > file.txt && git add . && git commit -m "Feature implementation"

# Practice cherry-pick
git checkout main
git cherry-pick feature-x

# Practice revert
git revert HEAD

# Practice reset
git reset --soft HEAD~1

# Practice stash
echo "unstaged" > file.txt
git stash
git status  # Clean working directory
git stash pop  # Restore changes
```

---

## Additional Resources

- [Git Documentation](https://git-scm.com/doc)
- [Git Reflog](https://git-scm.com/docs/git-reflog)
- [Undoing Changes](https://www.atlassian.com/git/tutorials/undoing-changes)


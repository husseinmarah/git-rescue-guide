# Git Rescue Guide
*How to deal with every undesired situation, step by step*

---

## Table of Contents

1. [Undoing Local Changes](#1-undoing-local-changes)
2. [Fixing Commits](#2-fixing-commits)
3. [Branch Mistakes](#3-branch-mistakes)
4. [Merge Conflicts](#4-merge-conflicts)
5. [Rebase Problems](#5-rebase-problems)
6. [Stash Rescue](#6-stash-rescue)
7. [Remote & Push/Pull Issues](#7-remote--pushpull-issues)
8. [Recovering Lost Work](#8-recovering-lost-work)
9. [History Rewriting](#9-history-rewriting)
10. [Tags & Releases](#10-tags--releases)
11. [Config & Identity Fixes](#11-config--identity-fixes)
12. [Submodule Problems](#12-submodule-problems)
13. [Quick Reference Cheatsheet](#13-quick-reference-cheatsheet)

---

## 1. Undoing Local Changes

### Discard all unstaged changes in a file
```bash
git checkout -- <file>
```
Throws away every edit to `<file>` since the last commit. Irreversible — the working-tree changes are gone.

### Discard ALL unstaged changes everywhere
```bash
git checkout -- .
```
Resets every tracked file to the last commit state. Untracked files are untouched.

### Remove untracked files and directories
```bash
git clean -fd
```
Permanently deletes files and directories that git has never tracked. Use `-n` first to preview what will be removed:
```bash
git clean -nfd
```

### Unstage a file (keep the edits in your working tree)
```bash
git restore --staged <file>
```
Moves the file back out of the index without touching your actual edits. The older equivalent is `git reset HEAD <file>`.

### Unstage everything
```bash
git restore --staged .
```
Empties the staging area entirely while leaving all working-tree changes intact.

### Discard both staged and unstaged changes (full reset to HEAD)
```bash
git restore --source=HEAD --staged --worktree <file>
```
The nuclear option for a single file — resets it to exactly what HEAD looks like.

---

## 2. Fixing Commits

### Amend the last commit message
```bash
git commit --amend -m "Corrected commit message"
```
Rewrites the most recent commit. Only safe **before** pushing to a shared remote.

### Add forgotten files to the last commit
```bash
git add <forgotten-file>
git commit --amend --no-edit
```
Folds the staged file into the previous commit without changing its message.

### Undo the last commit but keep the changes staged
```bash
git reset --soft HEAD~1
```
Rolls back by one commit; everything that was in it is now staged and ready to recommit.

### Undo the last commit and unstage the changes
```bash
git reset --mixed HEAD~1
```
Default behaviour of `git reset HEAD~1`. Removes the commit and unstages the changes, but keeps them in your working tree.

### Undo the last commit and throw away the changes
```bash
git reset --hard HEAD~1
```
Completely erases the last commit and all associated changes. Unrecoverable unless you find the SHA in `git reflog`.

### Undo multiple commits (keep changes)
```bash
git reset --soft HEAD~3
```
Rolls back three commits; all their changes land in the staging area as one big diff.

### Revert a commit safely (creates a new "undo" commit)
```bash
git revert <commit-sha>
```
The safe alternative when the commit has already been pushed. It adds a new commit that inverts the changes, leaving history intact.

### Revert a merge commit
```bash
git revert -m 1 <merge-commit-sha>
```
`-m 1` tells git which parent to treat as the "mainline". Required for merge commits; use `-m 2` if the mainline was on the other branch.

---

## 3. Branch Mistakes

### Rename a branch (local)
```bash
git branch -m old-name new-name
```
Renames the branch in place. If you're already on it, omit `old-name`.

### Delete a local branch
```bash
git branch -d branch-name      # safe — refuses if unmerged
git branch -D branch-name      # force-delete even if unmerged
```

### Recover a deleted branch (within the same session)
```bash
git reflog
git checkout -b branch-name <sha-from-reflog>
```
`reflog` keeps every HEAD movement for ~90 days. Find the last commit that was on the deleted branch and recreate it.

### Move commits to a new branch (you committed to the wrong branch)
```bash
git branch new-branch           # create new branch at current HEAD
git reset --hard HEAD~N         # roll back N commits on the current branch
git checkout new-branch         # switch to the new branch with your commits
```
The new branch now contains the commits; the original branch has been wound back.

### Move commits to an existing branch
```bash
git checkout correct-branch
git cherry-pick <sha1> <sha2>   # bring specific commits over
git checkout wrong-branch
git reset --hard HEAD~N         # remove them from the wrong branch
```

### Checkout a remote branch locally
```bash
git fetch origin
git checkout -b local-name origin/remote-name
```
Or with modern git shorthand:
```bash
git switch -t origin/remote-name
```

---

## 4. Merge Conflicts

### Show all files with conflicts
```bash
git diff --name-only --diff-filter=U
```

### Open a three-way merge tool
```bash
git mergetool
```
Launches the configured visual diff tool (set it with `git config --global merge.tool vimdiff` or a GUI like VS Code, IntelliJ, etc.).

### Accept "ours" for an entire conflicted file
```bash
git checkout --ours <file>
git add <file>
```
Keeps the version from the branch you're merging **into**.

### Accept "theirs" for an entire conflicted file
```bash
git checkout --theirs <file>
git add <file>
```
Keeps the version from the branch being merged **in**.

### Abort a merge in progress
```bash
git merge --abort
```
Returns everything to the state before the merge started.

### Continue after resolving all conflicts
```bash
git add <resolved-files>
git merge --continue
```

### Merge with a specific strategy
```bash
git merge -s ours other-branch    # keep all content from current branch
git merge -X theirs other-branch  # prefer incoming changes on conflicts
```

---

## 5. Rebase Problems

### Abort a rebase in progress
```bash
git rebase --abort
```
Returns the branch to exactly where it was before `git rebase` was called.

### Skip a conflicting commit during rebase
```bash
git rebase --skip
```
Discards the commit that caused the conflict and moves to the next one. Use only when the commit's changes are already covered by the base branch.

### Continue after resolving a rebase conflict
```bash
git add <resolved-files>
git rebase --continue
```

### Interactive rebase — edit, squash, reorder, or drop commits
```bash
git rebase -i HEAD~N
```
Opens an editor listing the last N commits. Actions per line:
- `pick` — keep as-is
- `reword` — keep but edit the message
- `edit` — pause to amend the commit
- `squash` — melt into the previous commit (keep both messages)
- `fixup` — melt into the previous commit (discard this message)
- `drop` — delete the commit entirely

### Undo a completed rebase
```bash
git reflog
git reset --hard HEAD@{N}     # N = the entry before the rebase started
```

---

## 6. Stash Rescue

### Stash all tracked changes (staged and unstaged)
```bash
git stash
```

### Stash including untracked files
```bash
git stash -u
```

### Give the stash a descriptive name
```bash
git stash push -m "WIP: refactoring auth flow"
```

### List all stashes
```bash
git stash list
```

### Apply the most recent stash (keep it in the list)
```bash
git stash apply
```

### Apply and remove the most recent stash
```bash
git stash pop
```

### Apply a specific stash
```bash
git stash apply stash@{2}
```

### Drop a specific stash entry
```bash
git stash drop stash@{1}
```

### Recover a dropped stash
```bash
git fsck --no-reflog | grep commit | awk '{print $3}' | xargs git log --oneline --no-walk
```
Lists "dangling" commits. If the stash is there, create a branch from its SHA:
```bash
git branch recovered-stash <sha>
```

### Create a branch from a stash (useful for large stashes)
```bash
git stash branch new-feature-branch stash@{0}
```
Creates a branch at the commit where the stash was made, then applies the stash to it.

---

## 7. Remote & Push/Pull Issues

### Push rejected because the remote has new commits
```bash
git pull --rebase origin main   # rebase your commits on top of the remote
git push origin main
```
Prefer `--rebase` over a plain merge pull to keep a cleaner history.

### Force-push after rewriting history (with safety net)
```bash
git push --force-with-lease origin branch-name
```
Refuses to push if someone else pushed after your last fetch — far safer than plain `--force`.

### Undo a push (create a revert commit on the remote)
```bash
git revert <sha>
git push origin main
```
Rewriting published history is disruptive to collaborators; prefer a revert commit.

### Remove a file accidentally pushed to the remote
```bash
git rm --cached <sensitive-file>
echo "<sensitive-file>" >> .gitignore
git commit -m "Remove sensitive file"
git push
```
For a complete purge from all history, use `git filter-repo`.

### Pull from a different remote branch than the tracking one
```bash
git pull origin other-branch
```

### Set or fix the upstream tracking branch
```bash
git branch --set-upstream-to=origin/main main
```

### Sync a fork with the original upstream
```bash
git remote add upstream https://github.com/original/repo.git
git fetch upstream
git checkout main
git merge upstream/main
```

### Fix "Your branch and 'origin/main' have diverged"
```bash
git fetch origin
git rebase origin/main        # or: git merge origin/main
```

### Prune stale remote-tracking references
```bash
git fetch --prune
```
Removes local references to remote branches that no longer exist.

### Change the remote URL (e.g., HTTPS → SSH)
```bash
git remote set-url origin git@github.com:user/repo.git
```

---

## 8. Recovering Lost Work

### Find where you were before a bad reset/checkout
```bash
git reflog
```
Shows every recent HEAD movement with timestamps. This is the most important recovery tool in git.

### Restore to a specific reflog position
```bash
git reset --hard HEAD@{3}
```

### Recover a specific file from a previous commit
```bash
git checkout <commit-sha> -- path/to/file
```
Brings a single file back from any point in history and stages it.

### Find which commit deleted a file
```bash
git log --diff-filter=D --summary -- path/to/deleted-file
```

### Restore a file that was deleted in a past commit
```bash
git checkout <commit-before-deletion>^ -- path/to/file
```

### Recover dangling commits and blobs (after garbage collection risk)
```bash
git fsck --lost-found
```
Writes dangling objects into `.git/lost-found/`. Useful after a hard reset that might have orphaned commits.

---

## 9. History Rewriting

### Remove a file from the entire git history
```bash
git filter-repo --path sensitive-file.txt --invert-paths
```
`git filter-repo` is the modern replacement for `git filter-branch`. Install it separately (`pip install git-filter-repo`). After running, force-push all branches and ask collaborators to re-clone.

### Change the author on recent commits
```bash
git rebase -i HEAD~N
# Mark target commits as "edit", then for each:
git commit --amend --author="Name <email@example.com>" --no-edit
git rebase --continue
```

### Globally fix wrong author across all commits (use sparingly)
```bash
git filter-repo --email-callback '
    return b"correct@email.com" if email == b"wrong@email.com" else email
'
```

### Squash all commits on a feature branch into one
```bash
git checkout main
git merge --squash feature-branch
git commit -m "Feature: description"
```

---

## 10. Tags & Releases

### Delete a tag locally
```bash
git tag -d v1.0.0
```

### Delete a tag on the remote
```bash
git push origin --delete v1.0.0
```

### Re-tag at a different commit (move a tag)
```bash
git tag -f v1.0.0 <new-sha>
git push origin --force v1.0.0
```

### Push all local tags at once
```bash
git push origin --tags
```

### List tags with their commit messages
```bash
git tag -n
```

---

## 11. Config & Identity Fixes

### Check current config values
```bash
git config --list --show-origin
```
Displays every setting and which config file it comes from (system, global, or local).

### Fix name and email globally
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Fix name/email for just the current repo
```bash
git config user.name "Your Name"
git config user.email "you@example.com"
```

### Set default branch name for new repos
```bash
git config --global init.defaultBranch main
```

### Set default editor
```bash
git config --global core.editor "code --wait"   # VS Code
git config --global core.editor "vim"
```

### Stop git from tracking file permission changes
```bash
git config core.fileMode false
```

### Fix line-ending issues (Windows ↔ Unix)
```bash
git config --global core.autocrlf input   # Mac/Linux
git config --global core.autocrlf true    # Windows
```

---

## 12. Submodule Problems

### Initialize and clone submodules after a fresh clone
```bash
git submodule update --init --recursive
```

### Update all submodules to their latest tracked commit
```bash
git submodule update --remote --merge
```

### Remove a submodule completely
```bash
git submodule deinit -f path/to/submodule
git rm -f path/to/submodule
rm -rf .git/modules/path/to/submodule
```

### Fix "already exists in the index" error when re-adding a submodule
```bash
git rm -r --cached path/to/submodule
```
Then re-add it with `git submodule add`.

---

## 13. Quick Reference Cheatsheet

| Situation | Command |
|-----------|---------|
| Discard unstaged file changes | `git checkout -- <file>` |
| Unstage a file | `git restore --staged <file>` |
| Undo last commit (keep changes) | `git reset --soft HEAD~1` |
| Undo last commit (lose changes) | `git reset --hard HEAD~1` |
| Undo a pushed commit safely | `git revert <sha>` |
| Stash work in progress | `git stash push -m "description"` |
| Abort a merge | `git merge --abort` |
| Abort a rebase | `git rebase --abort` |
| See all recent HEAD positions | `git reflog` |
| Recover a deleted branch | `git checkout -b name <sha>` |
| Restore a deleted file | `git checkout <sha> -- <file>` |
| Force push safely | `git push --force-with-lease` |
| Remove file from history | `git filter-repo --path <file> --invert-paths` |
| Sync fork with upstream | `git fetch upstream && git merge upstream/main` |
| Prune stale remote refs | `git fetch --prune` |
| Interactive rebase (last N) | `git rebase -i HEAD~N` |

---

> **Golden rules:**
> - `git reflog` is your time machine — it remembers everything for ~90 days.
> - Rewrite history only on branches that haven't been shared yet.
> - Prefer `git revert` over `git reset` on public branches.
> - Always use `--force-with-lease` instead of `--force` when pushing.

---
layout: default
title: git
parent: tools
grand_parent: cheatsheets
permalink: /docs/tools/git
nav_order: 7
---

# Git Cheat Sheet
{: .no_toc }
The most important and commonly used git commands, plus tips for undoing mistakes, rewriting history and debugging.

**External Resources**
- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git reference documentation](https://git-scm.com/docs)
- [GitHub Git Cheat Sheet (PDF)](https://education.github.com/git-cheat-sheet-education.pdf)
- [Oh Shit, Git!?!](https://ohshitgit.com/) — recipes for getting out of common messes

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## **Configuration**

### Identity & Defaults
```bash
git config --global user.name "Your Name"          # Set your name
git config --global user.email "you@example.com"   # Set your email
git config --global init.defaultBranch main        # Default branch for new repos
git config --global core.editor "code --wait"      # Default editor (e.g., VS Code)
git config --global pull.rebase true               # Rebase instead of merge on pull
git config --global push.autoSetupRemote true      # Auto-set upstream on first push
git config --global fetch.prune true               # Prune deleted remote branches on fetch
git config --global rerere.enabled true            # Remember conflict resolutions
```

### Line Endings
```bash
git config --global core.autocrlf true             # Windows: CRLF on checkout, LF on commit
git config --global core.autocrlf input            # macOS/Linux: convert CRLF to LF on commit
```

### Inspecting Config
```bash
git config --list --show-origin                    # All settings and the file they come from
git config --global --edit                         # Edit global config in your editor
git config user.email                              # Show a single value
```

### Aliases
```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.sw switch
git config --global alias.lg "log --oneline --graph --decorate --all"
```

---

## **Creating Repositories**

```bash
git init                                # Create a new local repository
git init -b main                        # ...with an explicit initial branch
git clone <url>                         # Clone a remote repository
git clone <url> <dir>                   # Clone into a specific directory
git clone --depth 1 <url>               # Shallow clone (latest commit only)
git clone --recurse-submodules <url>    # Clone including submodules
```

---

## **Staging & Committing**

### Status & Diffs
```bash
git status                              # Status of working tree and index
git status -sb                          # Short format with branch info
git diff                                # Unstaged changes
git diff --staged                       # Staged changes (alias: --cached)
git diff <branch1>..<branch2>           # Differences between branches
git diff --stat                         # Summary of changed files
git diff --word-diff                    # Word-level diff
```

### Staging
```bash
git add <file>                          # Stage a specific file
git add .                               # Stage all changes in current directory
git add -A                              # Stage all changes in the repo (incl. deletions)
git add -p                              # Interactively stage hunks
git rm <file>                           # Delete file and stage the removal
git rm --cached <file>                  # Untrack file but keep it on disk
git mv <old> <new>                      # Rename/move a file and stage it
```

### Committing
```bash
git commit -m "message"                 # Commit staged changes
git commit -am "message"                # Stage all tracked files and commit
git commit --amend                      # Amend last commit (message and/or content)
git commit --amend --no-edit            # Amend last commit, keep message
git commit --fixup <commit>             # Create a fixup commit (see autosquash below)
```

### Ignoring Files
```bash
echo "node_modules/" >> .gitignore      # Ignore a path
git check-ignore -v <file>              # Show which rule ignores a file
git rm -r --cached <path>               # Stop tracking a now-ignored path
```

---

## **Branching**

```bash
git branch                              # List local branches
git branch -a                           # List local and remote branches
git branch -vv                          # Show upstream and ahead/behind
git branch <name>                       # Create a branch
git switch <name>                       # Switch to a branch
git switch -c <name>                    # Create and switch to a new branch
git switch -                            # Switch to previous branch
git branch -m <old> <new>               # Rename a branch
git branch -d <name>                    # Delete a merged branch
git branch -D <name>                    # Force delete a branch
git branch --merged                     # Branches already merged into HEAD
```

> `git checkout <branch>` and `git checkout -b <branch>` still work; `switch`/`restore` are the clearer, modern replacements.

---

## **Merging & Rebasing**

### Merging
```bash
git merge <branch>                      # Merge a branch into the current branch
git merge --no-ff <branch>              # Always create a merge commit
git merge --squash <branch>             # Squash all changes into the index (then commit)
git merge --abort                       # Abort a conflicted merge
```

### Rebasing
```bash
git rebase <branch>                     # Replay current branch on top of <branch>
git rebase -i HEAD~<n>                  # Interactive rebase of the last n commits
git rebase -i --autosquash <base>       # Auto-apply fixup!/squash! commits
git rebase --onto <new> <old> <branch>  # Move a branch to a new base
git rebase --continue                   # Continue after resolving conflicts
git rebase --skip                       # Skip the current commit
git rebase --abort                      # Abort and restore original state
```

### Resolving Conflicts
```bash
git status                              # List conflicted files
git diff --name-only --diff-filter=U    # Only conflicted file names
git checkout --ours <file>              # Keep our version
git checkout --theirs <file>            # Keep their version
git mergetool                           # Open configured merge tool
git add <file>                          # Mark as resolved
git commit                              # Finish merge (or: git rebase --continue)
```

> During a rebase, `--ours` is the branch you're rebasing **onto** and `--theirs` is your commit being replayed — the opposite of a merge.

### Cherry-Picking
```bash
git cherry-pick <commit>                # Apply a commit to the current branch
git cherry-pick <a>..<b>                # Apply a range (excludes <a>)
git cherry-pick -x <commit>             # Record the source commit in the message
git cherry-pick --continue | --abort
```

---

## **Remotes**

### Managing Remotes
```bash
git remote -v                           # List remotes
git remote add origin <url>             # Add a remote
git remote set-url origin <url>         # Change a remote's URL
git remote rename <old> <new>           # Rename a remote
git remote remove <name>                # Remove a remote
git remote show origin                  # Details about a remote
```

### Fetch, Pull & Push
```bash
git fetch                               # Download changes from default remote
git fetch --all --prune                 # Fetch all remotes, drop deleted branches
git pull                                # Fetch and integrate (merge or rebase)
git pull --rebase                       # Fetch and rebase local commits on top
git push                                # Push current branch
git push -u origin <branch>             # Push and set upstream
git push --force-with-lease             # Safer force push (fails if remote moved)
git push origin --delete <branch>       # Delete a remote branch
```

> Prefer `--force-with-lease` over `--force`: it refuses to overwrite commits you haven't seen.

---

## **Inspecting History**

### Log
```bash
git log                                 # Full commit history
git log --oneline --graph --decorate --all  # Compact graph of all branches
git log -p <file>                       # Commits with diffs for a file
git log --follow <file>                 # History across renames
git log --stat                          # Files changed per commit
git log --author="name"                 # Filter by author
git log --since="2 weeks ago"           # Filter by date
git log --grep="fix"                    # Search commit messages
git log -S "functionName"               # Commits that added/removed a string (pickaxe)
git log main..feature                   # Commits in feature not in main
```

### Show & Blame
```bash
git show <commit>                       # Details and diff of a commit
git show <commit>:<path>                # File contents at a commit
git blame <file>                        # Who changed each line
git blame -L 10,20 <file>               # Blame a line range
git shortlog -sn                        # Commit count per author
```

---

## **Undoing Changes**

### Working Tree & Index
```bash
git restore <file>                      # Discard unstaged changes
git restore --staged <file>             # Unstage (keep changes)
git restore --source=<commit> <file>    # Restore a file from a commit
git clean -n                            # Dry run: list untracked files to delete
git clean -fd                           # Delete untracked files and directories
git clean -fdx                          # ...including ignored files
```

### Commits
```bash
git reset --soft HEAD~1                 # Undo last commit, keep changes staged
git reset --mixed HEAD~1                # Undo last commit, keep changes unstaged (default)
git reset --hard HEAD~1                 # Undo last commit, discard changes
git revert <commit>                     # New commit that undoes <commit> (safe for shared branches)
git revert -m 1 <merge-commit>          # Revert a merge commit
```

### Recovering Lost Work
```bash
git reflog                              # History of where HEAD has been
git reset --hard HEAD@{2}               # Go back to a reflog entry
git switch -c rescue <commit>           # Recover a deleted branch/commit
```

> `reset --hard`, `clean -f` and force pushes destroy work. Uncommitted changes cannot be recovered with `reflog`.

---

## **Stashing**

```bash
git stash                               # Stash tracked changes
git stash push -m "message"             # Stash with a message
git stash push -u                       # Include untracked files
git stash push -m "message" <file>      # Stash specific files
git stash list                          # List stashes
git stash show -p stash@{1}             # Show a stash's diff
git stash apply [stash@{n}]             # Apply a stash, keep it in the list
git stash pop [stash@{n}]               # Apply a stash and remove it
git stash branch <branch> [stash@{n}]   # Create a branch from a stash
git stash drop [stash@{n}]              # Delete a stash
git stash clear                         # Delete all stashes
```

> `git stash save` is deprecated; use `git stash push`.

---

## **Rewriting History**

> Only rewrite commits that haven't been shared, or coordinate with your team and push with `--force-with-lease`.

### Interactive Rebase
```bash
git rebase -i HEAD~<n>
```
In the editor, change `pick` on each line to:

| Command    | Effect                                   |
|:-----------|:-----------------------------------------|
| `reword`   | Change the commit message                |
| `edit`     | Stop to amend content (then `git commit --amend` and `git rebase --continue`) |
| `squash`   | Combine with previous commit, edit message |
| `fixup`    | Combine with previous commit, discard message |
| `drop`     | Remove the commit                        |
| *reorder*  | Move lines to reorder commits            |

### Fixup Workflow
```bash
git commit --fixup <commit>             # Record a fix for an earlier commit
git rebase -i --autosquash <commit>~1   # Fold it in automatically
```

### Remove Files / Sensitive Data from All History
Use [git-filter-repo](https://github.com/newren/git-filter-repo) (recommended over the deprecated `git filter-branch`):
```bash
brew install git-filter-repo
git filter-repo --path passwords.txt --invert-paths    # Remove a file everywhere
git filter-repo --replace-text expressions.txt         # Replace secrets listed in a file
git push --force --all && git push --force --tags
```

> Rotate any leaked credential immediately — rewriting history does not remove it from existing clones, forks or caches.

---

## **Tags**

```bash
git tag                                 # List tags
git tag -l "v1.*"                       # List tags matching a pattern
git tag <name>                          # Lightweight tag
git tag -a <name> -m "message"          # Annotated tag
git tag -a <name> <commit>              # Tag an older commit
git push origin <name>                  # Push a tag
git push origin --tags                  # Push all tags
git tag -d <name>                       # Delete a local tag
git push origin --delete <name>         # Delete a remote tag
git describe --tags                     # Nearest tag to HEAD
```

---

## **Advanced**

### Worktrees
```bash
git worktree add ../hotfix hotfix       # Check out a branch in another directory
git worktree add -b new ../new main     # New branch in a new worktree
git worktree list                       # List worktrees
git worktree remove ../hotfix           # Remove a worktree
```

### Bisect (find the commit that introduced a bug)
```bash
git bisect start
git bisect bad                          # Current commit is bad
git bisect good <commit>                # Last known good commit
# test, then mark each step: git bisect good | git bisect bad
git bisect run <test-script>            # Automate with a script (exit 0 = good)
git bisect reset                        # Finish and return to original HEAD
```

### Submodules
```bash
git submodule add <url> <path>          # Add a submodule
git submodule update --init --recursive # Initialize/update after clone
git submodule update --remote           # Pull latest from submodule remotes
```

### Patches & Archives
```bash
git format-patch -1 <commit>            # Create a patch file from a commit
git apply <file.patch>                  # Apply a patch (no commit)
git am <file.patch>                     # Apply a patch as a commit
git archive --format=zip HEAD > out.zip # Export a snapshot
```

### Maintenance
```bash
git gc                                  # Garbage collect and optimize
git fsck                                # Verify repository integrity
git count-objects -vH                   # Repository size
git maintenance start                   # Schedule background maintenance
```

---

## **Hooks**

Scripts in `.git/hooks/` (or a directory set via `core.hooksPath`) that run on git events. Make them executable; a non-zero exit aborts the action.

| Hook                 | Runs                                         |
|:---------------------|:---------------------------------------------|
| `pre-commit`         | Before a commit is created (lint, format)    |
| `commit-msg`         | After message is written (validate format)   |
| `pre-push`           | Before pushing (run tests)                   |
| `post-merge`         | After a merge/pull (install dependencies)    |

```bash
git config core.hooksPath .githooks     # Use versioned hooks from the repo
git commit --no-verify                  # Skip pre-commit and commit-msg hooks
```

---

## **Help**

```bash
git help <command>                      # Full manual page
git <command> -h                        # Short usage summary
```

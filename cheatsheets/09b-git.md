# Git

> FIELD CARD / REPOSITORIES, BRANCHES & REMOTES

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

Quick reference for common Git commands and workflows — repositories, branches, commits, and remote collaboration, one copy-ready block at a time.

**Init / Clone > Status > Stage > Commit > Branch > Merge > Push**

## Getting Started

- `git init` — Initialize a new repository
- `git clone url` — Clone a remote repository
- `git status` — Show working tree status

> Initialize and configure Git.

## Staging and Committing

- `git add file` — Stage a file
- `git add .` — Stage all changes
- `git commit --amend` — Amend last commit
- `git revert commit` — Revert a commit

> Add changes and create commits.

## Branches

- `git branch` — List branches
- `git branch name` — Create a branch
- `git switch name` — Switch branch
- `git switch -c name` — Create and switch
- `git branch -d name` — Delete local branch
- `git branch -D name` — Force delete branch

> Create, list, and switch branches.

## Merge and Rebase

- `git merge branch` — Merge branch into current
- `git merge --abort` — Abort merge in progress
- `git rebase branch` — Rebase onto branch
- `git rebase --abort` — Abort rebase in progress

> Combine branches and rewrite history.

## Remote Repositories

- `git remote -v` — List remotes
- `git fetch` — Fetch from remote
- `git pull` — Fetch and merge
- `git push` — Push to remote

> Work with remotes and synchronization.

## Stash

- `git stash` — Stash changes
- `git stash list` — List stashes
- `git stash pop` — Apply and remove latest
- `git stash clear` — Delete all stashes

> Temporarily save uncommitted changes.

## Worktrees

- `git worktree list` — List main and linked worktrees
- `git worktree prune` — Remove stale worktree entries

> Check out multiple branches at once.

## History and Diff

- `git log` — View commit history
- `git log --oneline` — Compact graph view
- `git log -p file` — History of a file
- `git show commit` — Show a commit
- `git blame file` — Show who changed each line
- `git reflog` — Show reference log (recovery)
- `git diff` — Unstaged diff
- `git diff --staged` — Staged diff

> Inspect history and changes.

## Undo and Cleanup

- `git restore file` — Discard local changes
- `git clean -fd` — Remove untracked files/dirs

> Discard or reset changes safely.

## Tags

- `git tag` — List tags
- `git tag v1.0.0` — Create tag
- `git tag -a v1.0.0` — Annotated tag
- `git push --tags` — Push all tags
- `git tag -d v1.0.0` — Delete local tag

> Create and manage tags.

## .gitignore

- `*.log` — Ignore all .log files
- `node_modules/` — Ignore directory
- `!important.log` — Negate ignore rule
- `**/build` — Ignore in any directory

> Exclude files from version control. For the full pattern syntax, see the .gitignore cheatsheet.

_Coverage: Kept 46 items across all 11 source sections. The PDF extraction truncates many commands mid-token or before their arguments; those were dropped rather than reconstructed, including both git config entries, the commit-message entry, branch rename, interactive rebase and cherry-pick, merge --no-ff, most remote add/set-url/remove and push variants, stash push/apply/drop, worktree add/lock/remove, branch-to-branch diff, restore/reset entries beyond git restore file, remote branch/tag deletion, and the untrack entry. Nothing was completed from outside knowledge._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

Quick reference for common Git commands and workflows — repositories, branches, commits, and remote collaboration, one copy-ready block at a time.

v1.0 · Dec 17, 2026
# Git & GitHub Cheatsheet

Grouped by what you're trying to *do*, not alphabetically — search by intent, not command
name. `[fact]` = this is how Git/GitHub actually works. `[convention]` = team-dependent;
confirm with your team before assuming.

---

## The 20 commands that are 95% of the job

| # | Command | What it does |
|---|---------|---------------|
| 1 | `git status` | What's changed, staged vs not |
| 2 | `git add -p` | Stage specific hunks, not whole files |
| 3 | `git commit -m "..."` | Save staged changes |
| 4 | `git diff` / `git diff --staged` | See unstaged / staged changes |
| 5 | `git log --oneline --graph --all` | Visual history overview |
| 6 | `git switch -c <branch>` | Create and switch to a branch |
| 7 | `git switch <branch>` | Switch branches |
| 8 | `git merge <branch>` | Combine another branch into current |
| 9 | `git rebase <branch>` | Replay current branch on top of another |
| 10 | `git rebase -i <base>` | Clean up commits before merging |
| 11 | `git fetch` | Update your view of the remote, safely |
| 12 | `git pull --rebase` | Fetch + replay your commits on top |
| 13 | `git push -u origin <branch>` | Push a new branch, set tracking |
| 14 | `git push --force-with-lease` | Safe force-push after rebasing your own branch |
| 15 | `git stash` / `git stash pop` | Shelve and restore uncommitted work |
| 16 | `git reset --soft HEAD~1` | Undo last commit, keep changes staged |
| 17 | `git revert <sha>` | Undo a commit safely on shared history |
| 18 | `git reflog` | Find anything that feels "lost" |
| 19 | `git cherry-pick <sha>` | Copy one commit onto current branch |
| 20 | `gh pr create` / `gh pr merge` | Open/merge a PR without leaving the terminal |

---

## I need to see what's going on

| Command | What it does | When you'd reach for it |
|---|---|---|
| `git status -sb` | Compact status with branch name | Quick check before every commit |
| `git diff` | Unstaged changes | "What have I changed but not staged?" |
| `git diff --staged` | Staged changes | "What will my next commit actually contain?" |
| `git log --oneline --graph --decorate --all` | Visual branch/commit graph | Understanding how branches relate |
| `git show <sha>` | Full diff + metadata for one commit | "What exactly did this commit change?" |
| `git log -p` | Full history with inline diffs | Deep-diving into how a file evolved |
| `git blame <file>` | Who last touched each line | "Who wrote this, and when?" |
| `git log -S"text"` | Commits that added/removed a string | "When was this exact string introduced?" |
| `git log --follow <file>` | File history across renames | Tracing a file that's been moved/renamed |
| `git branch -vv` | Local branches + tracked remote + ahead/behind | "Am I behind the remote right now?" |

## I need to stage/commit something precisely

| Command | What it does | When you'd reach for it |
|---|---|---|
| `git add -p` | Interactively stage hunks | One file has two unrelated changes |
| `git add -A` | Stage everything | Rare — usually too broad; prefer `-p` or explicit paths |
| `git commit --amend` | Replace the last commit | Fix a typo/forgotten file, **before** pushing |
| `git commit --amend --no-edit` | Same, keep the old message | Just adding a forgotten file to the last commit |
| `git commit --fixup=<sha>` | Tag a commit for later autosquash | Mid-review follow-up fixes |
| `git rebase -i --autosquash <base>` | Auto-reorders fixups next to targets | Cleaning up before merge |

## I need to branch/switch

| Command | What it does | When you'd reach for it |
|---|---|---|
| `git switch -c <name>` | Create + switch in one step | Starting new work |
| `git switch <name>` | Switch to an existing branch | Moving between existing work |
| `git switch -` | Switch to the previous branch | Quick back-and-forth |
| `git branch -d <name>` | Delete a branch (safe, refuses if unmerged) | Cleaning up after a merge |
| `git branch -D <name>` | Force delete, even if unmerged | You're certain the work isn't needed — be sure |
| `git checkout <sha>` | Detach HEAD at a specific commit | Looking at old history without a branch |

## I need to combine branches

| Command | What it does | When you'd reach for it |
|---|---|---|
| `git merge <branch>` `[convention]` | Three-way or fast-forward merge | Team prefers preserving exact history |
| `git merge --no-ff <branch>` `[convention]` | Force a merge commit | Team wants visible record that a branch existed |
| `git rebase <branch>` `[convention]` | Replay commits on top | Team prefers linear history; only on branches you own |
| `git rebase -i <branch>` | Interactive rebase — squash/reorder/reword | Cleaning up before opening/merging a PR |

## I need to fix a merge/rebase conflict

| Command | What it does | When you'd reach for it |
|---|---|---|
| `git status` | Lists conflicted files | First thing to run mid-conflict |
| (edit file, remove `<<<`/`===`/`>>>` markers) | Manual resolution | Partial overlap — need pieces of both sides |
| `git checkout --ours <file>` | Take your side entirely | Whole file should be your version |
| `git checkout --theirs <file>` | Take their side entirely | Whole file should be the other version |
| `git add <file>` | Mark conflict resolved | After any of the above |
| `git commit` (merge) / `git rebase --continue` (rebase) | Finish the operation | Once all conflicts are staged |
| `git merge --abort` / `git rebase --abort` | Bail out entirely | Resolution is going badly — start over |
| `git mergetool` | Visual 3-pane resolution | Prefer a GUI over inline markers |

## I need to undo something

| Command | What it does | When you'd reach for it |
|---|---|---|
| `git reset --soft HEAD~1` | Undo last commit, keep it all staged | Want to redo the commit differently |
| `git reset HEAD~1` (mixed) | Undo last commit, unstage but keep files | Want to re-stage selectively |
| `git reset --hard HEAD~1` | Undo last commit, discard changes entirely | You're certain you don't want it — **destructive** |
| `git revert <sha>` | New commit that undoes an old one | The bad commit is already pushed/shared |
| `git checkout -- <file>` / `git restore <file>` | Discard uncommitted changes to one file | Local edit you don't want, not yet committed |
| `git reflog` | Every place HEAD has pointed, locally | Anything feels "lost" — this almost always finds it |

## I need to grab work from elsewhere

| Command | What it does | When you'd reach for it |
|---|---|---|
| `git cherry-pick <sha>` | Copy one commit onto current branch | Need just one fix from another branch |
| `git stash` | Shelve uncommitted changes | Need to switch context without committing |
| `git stash pop` | Restore + remove the shelved changes | Coming back to that work |
| `git stash apply` | Restore, keep in the stash list | Want to apply the same stash to multiple branches |

## I need to sync with the remote

| Command | What it does | When you'd reach for it |
|---|---|---|
| `git fetch` | Update `origin/*`, don't touch local branches | Always safe, costs nothing, do this often |
| `git fetch --prune` | Also remove refs to branches deleted remotely | Cleaning up stale remote-tracking branches |
| `git pull` | Fetch + merge | Team convention favors merge commits on pull |
| `git pull --rebase` `[convention]` | Fetch + rebase your local commits on top | Team prefers linear history (common default) |
| `git push -u origin <branch>` | Push + set tracking | First push of a new branch |
| `git push --force-with-lease` | Safe force-push | After rebasing/amending **your own already-pushed** commits |
| `git push --force` | Unconditional force-push | Avoid — use `--force-with-lease` instead, always |

## I need tags and releases

| Command | What it does | When you'd reach for it |
|---|---|---|
| `git tag -a v1.0.0 -m "..."` | Annotated tag (recommended) | Marking a real release |
| `git tag v1.0.0` | Lightweight tag | Quick/personal marker, not a real release |
| `git push origin v1.0.0` | Push one tag | Tags aren't pushed automatically |
| `git push origin --tags` | Push all local tags | Bulk-syncing tags |

## GitHub / PR workflow (gh CLI)

| Command | What it does | When you'd reach for it |
|---|---|---|
| `gh pr create --fill` | Open a PR, auto-filled from last commit | Quick PR from the terminal |
| `gh pr list` | List open PRs | Checking what's in flight |
| `gh pr checkout <number>` | Fetch and switch to a PR's branch | Reviewing someone else's PR locally |
| `gh pr review <number> --approve` | Approve from the terminal | Fast review workflow |
| `gh pr merge <number> --squash` `[convention]` | Merge with a chosen strategy | Merging without opening a browser |
| `gh run list` / `gh run watch` | See/follow CI runs | Checking on Actions without the web UI |

---

## "Oh no" — recovery steps

### Committed to the wrong branch
```bash
git log --oneline -1              # note the SHA of the commit you want to move
git reset --soft HEAD~1            # undo the commit on the wrong branch, keep changes staged
git stash                           # shelve the staged changes
git switch <correct-branch>
git stash pop
git add .
git commit -m "your message"
```

### Committed a secret (API key, password, .env file)
```bash
# If it hasn't been pushed yet: just amend it out.
git reset --soft HEAD~1
# remove the secret from the file, then:
git add .
git commit -m "your message"
```
**If it has already been pushed:** deleting the file in a new commit is NOT enough — the
secret still exists in history and is downloadable via any old commit's SHA.
1. **Immediately rotate/revoke the secret at the source** (this matters more than the Git
   cleanup — assume it's compromised the moment it was pushed publicly).
2. Purge it from history with `git filter-repo` (modern, recommended over the older
   `git filter-branch`):
   ```bash
   git filter-repo --path path/to/secret-file --invert-paths
   ```
3. Force-push the rewritten history and have every collaborator re-clone (rewritten
   history breaks their local copies — this is a rare justified use of a full rewrite,
   communicate it to the team first).

### Pushed to main by accident (no branch protection yet)
```bash
git log --oneline -1                 # note the SHA
git reset --soft HEAD~1                # undo locally
git switch -c fix/proper-branch          # move the work to a real branch
git push -u origin fix/proper-branch
cd <original clone or ask a teammate>
git push origin +<sha-before-your-commit>:main   # carefully reset the remote main
```
Coordinate with your team before force-pushing `main` under any circumstances — this is
one of the few situations where a quick Slack message first is mandatory, not optional.

### Deleted a branch with unmerged work still on it
```bash
git reflog                            # find the SHA the branch used to point at
# look for a line like: <sha> HEAD@{n}: commit: <your commit message>
git switch -c <branch-name> <sha>
```
Works as long as the reflog still has the entry (default retention ~90 days) and nobody's
run aggressive garbage collection in between.

### Force-pushed over a colleague's work
```bash
# On the colleague's machine — their reflog still has their version:
git reflog
git switch -c recovered-work <their-lost-sha>
git push -u origin recovered-work
```
Then manually reconcile `recovered-work` with the current state of the branch (merge or
rebase, case by case) — there's no fully automatic fix once a force-push has landed and
someone else has already fetched or built on the old state.

### Rebase went wrong mid-way
```bash
git rebase --abort
```
Always available while a rebase is in progress (conflict markers present, "REBASE-i" in
your prompt/status) — returns you to exactly the state before you ran `git rebase`.

### Merged the wrong branch
```bash
git reset --hard HEAD~1     # if the merge commit is the very last thing and NOT pushed yet
# OR, if it's already pushed/shared:
git revert -m 1 <merge-commit-sha>    # -m 1 keeps the "mainline" parent, undoes the merge's changes
```

### Force-push rejected ("stale info")
```bash
git fetch origin
git log --oneline main..origin/main    # see what changed on the remote that you didn't have
git rebase origin/main                    # or merge, per team convention
git push --force-with-lease                 # retry now that you've reconciled
```

### Detached HEAD and you made commits you don't want to lose
```bash
git branch -c rescued-work    # or: git switch -c rescued-work
```
Run this **before** switching to any other branch — once you switch away without saving
a ref, recovery requires `git reflog` instead (still works, just an extra step).

---

## Fact vs. convention, quick reference

**Fact (how Git/GitHub actually works, not opinion):**
- Commits are full snapshots, not diffs
- A branch is a pointer to one commit, nothing more
- Rebase creates new commit SHAs; merge does not
- `.gitignore` doesn't affect already-tracked files
- Tags don't move; branches do
- `--force-with-lease` checks for remote changes since your last fetch; `--force` doesn't

**Convention (your team decides, always confirm):**
- Merge vs. rebase for integrating branches
- Which GitHub merge strategy (merge commit / squash / rebase)
- Git Flow vs. GitHub Flow vs. trunk-based
- Conventional Commits format
- Branch naming scheme
- Whether `pull.rebase` is the default
- Required number of PR approvals, required status checks

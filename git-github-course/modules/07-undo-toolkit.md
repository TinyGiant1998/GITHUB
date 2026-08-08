# Module 07 — The Undo Toolkit: reset, revert, reflog, cherry-pick

## 1. What this solves

Mistakes happen constantly — wrong branch, bad commit, need one commit from another
branch without the rest. This module is the difference between "I broke something and
I'm not sure I can get it back" and "I broke something, give me thirty seconds." Every
one of these tools solves a specific "I need to undo X specifically" problem.

## 2. Mental model

**reset** moves your branch pointer (and optionally staging/working directory) to a
different commit. Three modes, each touching one more "tree" than the last:

```
git reset --soft <commit>    → moves branch pointer only. Staging + working dir untouched.
                                (your changes sit "staged," ready to recommit differently)

git reset --mixed <commit>   → moves branch pointer + resets staging area.
                                (DEFAULT if you omit the flag. Changes become unstaged,
                                 but still present in your working directory)

git reset --hard <commit>    → moves branch pointer + staging + working directory.
                                (changes are GONE from disk — the only genuinely
                                 destructive one of the three)
```

```
HEAD → C3 (current)
       C2
       C1

git reset --soft C1:   HEAD → C1, but C2's and C3's changes are staged, ready to recommit
git reset --hard C1:   HEAD → C1, and C2/C3's changes vanish from disk entirely
```

**revert** doesn't move anything backward — it creates a *new* commit that undoes a
previous one's changes, leaving history intact and forward-only. This is the only one of
these four that's safe on already-shared/pushed history, because nothing is rewritten.

```
Before:  C1 ← C2 ← C3 (bad commit)
After revert C3:  C1 ← C2 ← C3 ← C4 (C4's content = the exact inverse of C3's changes)
```

**reflog** is Git's private log of every place `HEAD` has pointed, on your machine, even
across resets, rebases, and branch deletions. It's not shared, not pushed, and is your
real safety net — nearly everything that feels "lost" is still in here.

**cherry-pick** takes one specific commit from anywhere and replays it onto your current
branch — useful for "I need just that one bugfix from another branch, not everything
else on it."

## 3. The commands

```bash
git reset --soft <commit>     # move branch pointer, keep everything staged
git reset --mixed <commit>     # move branch pointer, unstage (default mode)
git reset --hard <commit>      # move branch pointer, discard all changes (destructive)
git reset HEAD~1                 # shorthand: undo the last commit (mixed by default)
git revert <commit>              # create a new commit that undoes <commit>
git revert --no-commit <c1> <c2> # revert multiple, stage them, commit once yourself
git reflog                        # show every place HEAD has pointed, most recent first
git reflog show <branch>          # reflog scoped to one branch
git cherry-pick <commit>           # apply one commit's changes onto the current branch
git cherry-pick <c1>..<c2>          # apply a range of commits
git cherry-pick --abort              # bail out of a conflicted cherry-pick
```

## 4. Hands-on lab

**Step 1 — reset --soft: undo a commit but keep the work staged**

```bash
git switch main
echo "draft paragraph" > article.md
git add article.md
git commit -m "Add article draft"
git reset --soft HEAD~1
git status
```
Expected:
```
Changes to be committed:
        new file:   article.md
```
The commit is gone, but the content is fully staged — ready to recommit with a better
message or combined with more changes.

```bash
git commit -m "Add first draft of article"
```

**Step 2 — reset --mixed: undo staging, keep the file**

```bash
echo "second paragraph" >> article.md
git add article.md
git reset HEAD
git status
```
Expected: `article.md` shows as modified but **not staged** — the edit is still on disk,
just no longer queued for commit.

**Step 3 — reset --hard: the destructive one, used deliberately**

```bash
git add article.md
git commit -m "Add second paragraph"
echo "bad experimental content" >> article.md
git reset --hard HEAD
cat article.md
```
Expected: the experimental line is gone entirely — `--hard` discarded the uncommitted
change completely. (This is safe here because you hadn't committed it — reset --hard
only endangers uncommitted work or commits you deliberately move past.)

**Step 4 — revert: undo safely on shared history**

```bash
git log --oneline -3
git revert HEAD
```
Expected: an editor opens with a pre-filled message like `Revert "Add second paragraph"`.
Save it.
```bash
git log --oneline -3
cat article.md
```
Expected: a **new** commit exists undoing the previous one; the second paragraph is gone
from the file, but the original commit is still visible in history (unlike reset).

**Step 5 — reflog: find something you "lost"**

```bash
echo "important work" > important.txt
git add important.txt
git commit -m "Important work"
git reset --hard HEAD~1
git log --oneline
```
Expected: "Important work" commit is gone from `git log`. Now recover it:
```bash
git reflog
```
Expected: a list including something like:
```
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
e4f5g6h HEAD@{1}: commit: Important work
```
```bash
git reset --hard e4f5g6h
cat important.txt
```
Expected: the file and commit are both back.

**Step 6 — cherry-pick: grab one commit from another branch**

```bash
git switch -c side-branch
echo "useful fix" > fix.txt
git add fix.txt
git commit -m "Fix an important bug"
echo "unrelated experiment" > experiment.txt
git add experiment.txt
git commit -m "Unrelated experimental change"
git switch main
git log --oneline side-branch     # find the SHA of "Fix an important bug"
git cherry-pick <that-sha>
git log --oneline
```
Expected: `main` now has the bugfix commit, and only that one — not the unrelated
experimental commit.

## 5. Break it on purpose

Trigger a cherry-pick conflict and recover, then compare `reset --hard` regret to
`reflog` recovery one more time under a slightly more stressful setup:

```bash
git switch side-branch
echo "conflicting content" > important.txt
git add important.txt
git commit -m "Change important.txt on side branch"
git switch main
echo "different conflicting content" > important.txt
git add important.txt
git commit -m "Change important.txt on main"
git cherry-pick side-branch
```
Expected:
```
CONFLICT (content): Merge conflict in important.txt
```
Resolve like any conflict:
```bash
# edit important.txt, remove markers
git add important.txt
git cherry-pick --continue
```

Now the harder recovery: force a `--hard` reset mistake that jumps back *several*
commits, then recover using reflog:
```bash
git log --oneline -5
git reset --hard HEAD~3      # deliberately go back too far
git log --oneline
```
```bash
git reflog
# find the entry showing HEAD before the reset — usually HEAD@{1}
git reset --hard HEAD@{1}
git log --oneline -5
```
Expected: fully restored to before the over-eager reset. The lesson: reflog entries
persist for ~90 days by default even after `reset --hard` — it is very hard to
*permanently* lose committed work through reset alone.

## 6. Check yourself

1. Which reset mode should you use to undo a commit but keep its changes staged?
2. Why is `revert` the only safe option of these four on a branch others have already
   pulled?
3. Does `reflog` track branches, or does it track where `HEAD` has been on your machine
   specifically?
4. If a cherry-pick conflicts, how do you finish it — same as a merge conflict, or
   different?
5. What's genuinely at risk with `git reset --hard` that isn't at risk with `--soft` or
   `--mixed`?

<details>
<summary>Answers</summary>

1. `--soft` — it moves the branch pointer back but leaves everything staged, ready to
   recommit.
2. Because it doesn't rewrite any existing commit or move any pointer backward — it adds
   a brand-new forward commit, so anyone who already has the history sees a clean
   continuation, not a rewrite.
3. Specifically where `HEAD` has pointed on your local machine — it's not shared or
   pushed, and it includes moves from resets, checkouts, rebases, and commits, not just
   branch-level history.
4. Same mechanics as a merge conflict — edit the file, remove conflict markers, `git add`,
   then `git cherry-pick --continue` instead of `git commit` directly.
5. `--hard` overwrites your actual working directory files, discarding any uncommitted
   changes permanently (no reflog entry saves *uncommitted* work — only committed
   snapshots are recoverable that way).

</details>

## 7. What a senior would say in review

`reset --hard` on a branch with unpushed work is genuinely fine to use freely once you
trust reflog as a safety net — the real risk is uncommitted changes, so the habit worth
having is: commit early and often on your own branch (you can always squash/clean it up
later with rebase), because a commit is nearly unlosable but an uncommitted edit is one
`--hard` reset away from gone. And on a shared/pushed branch, default to `revert`, not
`reset`, when the fix is "undo that last commit" — it's the version of "undo" that
doesn't require anyone else to do anything.

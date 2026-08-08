# Module 15 — Merge Strategies & Protected Branches

## 1. What this solves

GitHub offers three different ways to actually merge an approved PR into `main`, and they
produce meaningfully different history. Picking the "wrong" one for your team's convention
doesn't break anything technically, but it does make `git log` and `git blame` behave
differently than everyone expects. Protected branches are how a team enforces "you cannot
merge without review/passing CI," turning convention into an actual guardrail.

## 2. Mental model

Three merge strategies GitHub offers when clicking the merge button on a PR:

```
Merge commit (default):
main:  C1 ← C2 ←──────── M
              \          /
feature:       C3 ← C4 ──
Every commit from the branch is preserved, plus a merge commit joining them.

Squash and merge:
main:  C1 ← C2 ← S
Every commit from the branch (C3, C4, however many) is collapsed into ONE new
commit (S) on main. The branch's individual commit history is discarded from
main's line (still visible on the closed PR itself, just not in main's log).

Rebase and merge:
main:  C1 ← C2 ← C3' ← C4'
Each commit from the branch is individually replayed onto main — linear
history, but EVERY commit is preserved individually (unlike squash).
```

Which one a team picks changes what `git log main` and `git blame` look like forever
after — squash means one entry per PR (clean, but loses granular commit-level history on
main); merge commit preserves everything but can get noisy with many small teams merging
often; rebase-and-merge is a middle ground (linear, all commits kept) but replays each
commit individually, meaning a genuinely broken intermediate commit (like the "wip, fix
typo" mess from Module 06) stays visible unless squashed first.

## 3. The commands / settings

These are repo settings, not Git commands — Settings → General → "Pull Requests" section
on GitHub:
```
[ ] Allow merge commits
[ ] Allow squash merging
[ ] Allow rebase merging
```
A team typically enables only one or two, to keep history consistent.

Branch protection — Settings → Branches → Add branch protection rule:
```
Branch name pattern: main
[x] Require a pull request before merging
    [x] Require approvals (minimum: 1)
    [x] Dismiss stale approvals when new commits are pushed
[x] Require status checks to pass before merging
    [x] Require branches to be up to date before merging
[x] Require conversation resolution before merging
[ ] Include administrators   (whether even repo admins must follow these rules)
```

Resolving a PR that's fallen behind `main` — two options, same tradeoff as Module 06:
```bash
git switch feature-branch
git merge main          # OR
git rebase main
git push                 # (--force-with-lease required after rebase, since it's shared/pushed)
```

## 4. Hands-on lab

**Step 1 — Configure your repo's merge strategy settings**

On GitHub → Settings → General → scroll to "Pull Requests." Uncheck "Allow merge commits"
and "Allow rebase merging," leaving only "Allow squash merging" checked — pick squash for
this practice repo, since it produces the cleanest `main` history for a solo learning
repo with messy in-progress commits.

**Step 2 — Set up branch protection on main**

Settings → Branches → Add rule → branch name pattern `main`:
- Check "Require a pull request before merging"
- Check "Require approvals," set to 1
  (Note: if you're the sole collaborator, GitHub may let you merge your own PR anyway, or
  you may need to temporarily lower this to test the flow solo — call this out as
  something to configure for real once teammates exist.)
- Check "Require status checks to pass before merging" (there won't be any configured
  yet — Module 17 sets up real CI checks to require here)

**Step 3 — Try to push directly to main and get blocked**

```bash
git switch main
echo "direct push attempt" > direct.txt
git add direct.txt
git commit -m "Attempt direct push to protected main"
git push
```
Expected:
```
! [remote rejected] main -> main (protected branch hook declined)
```
This is the protection working as intended. Recover properly:
```bash
git reset --soft HEAD~1
git switch -c fix/proper-branch-workflow
git push -u origin fix/proper-branch-workflow
```
Open a PR instead, and merge through the normal flow.

**Step 4 — Experience squash-and-merge's effect on history**

```bash
git switch fix/proper-branch-workflow
echo "second line" >> direct.txt
git add direct.txt
git commit -m "wip"
echo "third line" >> direct.txt
git add direct.txt
git commit -m "fix typo"
git push
```
Open/update the PR, get it approved (or approve your own if your protection settings
allow), and merge using **Squash and merge**.
```bash
git switch main
git pull
git log --oneline -3
```
Expected: `main` shows **one** clean commit for the whole PR — the "wip"/"fix typo"
messiness never appears in main's history, even though it existed on the branch.

**Step 5 — Resolve a PR that's fallen behind main**

```bash
git switch -c feature/behind-main
echo "feature work" > behind.txt
git add behind.txt
git commit -m "Add feature work"
git push -u origin feature/behind-main
# Meanwhile, simulate main moving forward:
git switch main
echo "unrelated main update" >> README.md
git add README.md
git commit -m "docs: unrelated update"
git push
git switch feature/behind-main
git status
```
GitHub will show "This branch is out of date with the base branch" on the PR. Resolve
with a rebase (team preference — merge would also work):
```bash
git rebase main
git push --force-with-lease
```
Expected: PR updates, "out of date" warning clears.

## 5. Break it on purpose

Try to merge a PR with a failing required status check (once Module 17 sets up real CI,
this becomes concrete — for now, simulate the *concept* by requiring a check that doesn't
exist yet):

In branch protection settings, add a required status check name that no workflow
currently produces (e.g. type in `ci/tests` manually if GitHub allows a placeholder, or
note this as a forward reference). Expected once Module 17's CI exists: a PR cannot be
merged — the merge button is grayed out — until that named check reports success. This is
the concrete mechanism behind "CI is required to pass before merge," which Module 17
builds for real.

## 6. Check yourself

1. What's the practical difference in `main`'s resulting history between merge commit,
   squash, and rebase-and-merge?
2. Why would "Dismiss stale approvals when new commits are pushed" matter for review
   integrity?
3. What happens if you try to push directly to a branch with "Require a pull request
   before merging" enabled?
4. When a PR shows "out of date with base branch," what are the two ways to fix it, and
   what's the tradeoff?

<details>
<summary>Answers</summary>

1. Merge commit keeps every branch commit plus adds a joining commit. Squash collapses
   the entire branch into one commit on main, discarding individual commit granularity
   from main's log. Rebase-and-merge keeps every branch commit individually but replays
   them linearly, with no merge commit.
2. Without it, an approval given on an earlier version of the diff would still count even
   after new, unreviewed commits are pushed — someone could approve early code and have
   that approval silently cover later changes nobody actually looked at.
3. GitHub rejects the push outright with a "protected branch hook declined" error — you're
   forced through a PR instead, which is the point of the setting.
4. Merge `main` into the feature branch (creates a merge commit, safe, no history
   rewrite) or rebase the feature branch onto `main` (linear, but rewrites the branch's
   commits, requiring a force-push) — same tradeoff discussed for rebase vs merge
   generally.

</details>

## 7. What a senior would say in review

Merge strategy is genuinely a team convention worth confirming explicitly in your first
week rather than assuming — some teams have strong opinions (often squash, for a clean
`main`) and get annoyed by a rogue merge-commit PR breaking the pattern. Branch protection
settings are usually set once by a lead/admin and rarely revisited — if you ever have
admin access and are unsure what to require, "PR + 1 approval + passing CI" is a safe,
common default that covers the vast majority of teams' actual needs.

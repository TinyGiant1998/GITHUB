# Module 02 — The Three Trees & the Basic Workflow

## 1. What this solves

`git add` then `git commit` looks like one step to a beginner, but the staging area in
between is what lets you commit *exactly* the change you mean to — not "everything that
happens to be different right now." Teams that skip this end up with commits mixing an
unrelated debug `console.log` alongside the actual fix, because nobody looked at what was
about to be committed.

## 2. Mental model

Git tracks three "trees" (snapshots) at once:

```
Working Directory  →  Staging Area (Index)  →  HEAD (last commit)
  (your files,          (what "git add"          (what's already
   as edited)             has staged)              committed)
```

- **Working directory**: the actual files on disk, editable, possibly messy.
- **Staging area / index**: your draft of the next commit. `git add` copies changes here.
- **HEAD**: the last commit on your current branch — the known-good, saved state.

`git diff` compares working directory → staging area (unstaged changes).
`git diff --staged` compares staging area → HEAD (what the next commit will contain).

```
Working Dir:   file.txt = "hello world v3"
Staging:       file.txt = "hello world v2"   ← git add hasn't run for the latest edit
HEAD:          file.txt = "hello world v1"

git diff          → shows v2 → v3 (what add hasn't caught up on)
git diff --staged → shows v1 → v2 (what commit will actually save)
```

## 3. The commands

```bash
git status                  # what's changed, staged vs not
git status -sb              # short form: branch + one line per file
git add <file>               # stage a specific file
git add -A                   # stage everything (new, modified, deleted)
git add -p                   # interactively stage hunks within a file — the important one
git diff                     # unstaged changes (working dir vs staging)
git diff --staged            # staged changes (staging vs HEAD)
git commit -m "message"      # commit staged changes
git commit --amend           # replace the last commit (message and/or content)
git commit --amend --no-edit # replace last commit's content, keep the same message
git show <sha>                # full diff + metadata for one commit
git log                       # full history
git log --oneline            # one line per commit
git log --oneline --graph --decorate --all   # the one worth memorizing
git log -p                    # history with full diffs inline
git log --stat                # history with file-change summaries
```

## 4. Hands-on lab

**Step 1 — See the three trees diverge**

```bash
echo "line one" > notes.txt
git status -sb
```
Expected:
```
## main
?? notes.txt
```
`??` = untracked — exists in working directory only.

**Step 2 — Stage it, check status again**

```bash
git add notes.txt
git status -sb
```
Expected:
```
## main
A  notes.txt
```
`A` in the first column = staged addition.

**Step 3 — Edit again after staging**

```bash
echo "line two" >> notes.txt
git status -sb
```
Expected:
```
## main
A  notes.txt
 M notes.txt
```
Both letters appear: staged addition (first column) *and* an unstaged modification
(second column) — because you changed the file again after `git add`.

**Step 4 — Prove diff vs diff --staged show different things**

```bash
git diff              # shows only "line two" being added — the unstaged part
git diff --staged     # shows only "line one" — what's actually staged so far
```

**Step 5 — Stage the rest and commit**

```bash
git add notes.txt
git commit -m "Add notes with two lines"
git log --oneline
```

**Step 6 — Practice git add -p**

```bash
echo "line three" >> notes.txt
echo "line four" >> notes.txt
git add -p notes.txt
```
Git will show each hunk and prompt `Stage this hunk [y,n,q,a,d,s,e,?]?`. Type `s` to
split if it offers, or `y`/`n` per hunk. This is the real-world tool for "I made two
unrelated changes in one file and need two separate commits."

**Step 7 — Amend a commit**

```bash
git commit -m "Add notes with three lnes"   # typo on purpose
git commit --amend -m "Add notes with three lines"
git log --oneline
```
Expected: still one commit at that point in history — `--amend` replaced it rather than
adding a new one. Note the SHA changed (it's a genuinely new commit object).

## 5. Break it on purpose

Amend a commit that's already been pushed, and see the mismatch it causes:

```bash
git push -u origin main
echo "one more line" >> notes.txt
git add notes.txt
git commit --amend --no-edit
git push
```
Expected failure:
```
! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs...
```
This is Git protecting you: amend rewrote history that's already public. Recover the
*correct* way (not force-push yet — that's Module 09/`--force-with-lease`):

```bash
git log --oneline           # confirm your amended commit is what you want to keep
git push --force-with-lease
```
This is safe here because you're the only one who has pushed to this branch. On a shared
branch, this exact situation is why `--amend` on already-pushed commits is a judgment
call, covered in Module 09.

## 6. Check yourself

1. What's the difference between `git diff` and `git diff --staged`?
2. If a file shows both `A` and `M` in `git status -sb`, what does that mean?
3. Why would you ever use `git add -p` instead of `git add <file>`?
4. Does `git commit --amend` create a new commit object or edit the old one in place?

<details>
<summary>Answers</summary>

1. `git diff` = working directory vs staging area (what hasn't been staged yet).
   `git diff --staged` = staging area vs HEAD (what the next commit will actually contain).
2. The file was staged, then modified again afterward — part of it is staged, part isn't.
3. When a single file has two logically separate changes that should be two different
   commits — `-p` lets you stage one hunk at a time instead of the whole file.
4. It creates a brand-new commit object (new SHA) and moves the branch ref to point at it;
   the old commit object still technically exists until garbage collected, which is why
   `reflog` can recover it.

</details>

## 7. What a senior would say in review

`git add -A && git commit -m "updates"` is the single most common tell of someone not
looking at their diff before committing. A senior will ask you to split that PR, or worse,
find an unrelated debug line in production. The habit that actually matters: run
`git diff --staged` right before every commit, every time, as a final read of exactly
what you're about to save — not what you think you changed.

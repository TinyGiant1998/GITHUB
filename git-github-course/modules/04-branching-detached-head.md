# Module 04 — Branching, switch vs checkout, Detached HEAD

## 1. What this solves

Without branches, every experiment happens directly on the code everyone else depends on.
Branches let you build a feature, break things, and iterate — invisibly to the rest of
the team — until it's ready to merge. On a real team, "which branch am I on and did I
just commit to the wrong one" is a daily question in your first month; this module builds
the instinct to always check.

## 2. Mental model

A branch is a movable pointer to a commit (Module 01). Creating a branch doesn't copy
any files — it just adds a new named pointer at your current commit.

```
Before:                          After "git branch feature-x":

  main                             main         feature-x
   |                                |              |
   v                                v              v
  C1 ← C2 ← C3                     C1 ← C2 ← C3
                                              (both point at C3, nothing copied)
```

Committing on a branch moves *only that branch's pointer* forward:

```
  main                    feature-x
   |                         |
   v                         v
  C1 ← C2 ← C3 ← C4 (new commit only advances feature-x)
```

`HEAD` normally points at a branch, which points at a commit — that's "attached." If you
check out a commit directly (not a branch), HEAD points straight at that commit with no
branch in between — that's **detached HEAD**. New commits made there aren't on any
branch; they become unreachable the moment you switch away, unless you create a branch to
save them first.

```
Attached (normal):        Detached:
HEAD → main → C3          HEAD → C2  (no branch — a "loose" state)
```

## 3. The commands

```bash
git branch                       # list local branches
git branch <name>                # create a branch (doesn't switch to it)
git branch -d <name>              # delete a branch (safe — refuses if unmerged)
git branch -D <name>              # force delete (even if unmerged — dangerous)
git branch -m <old> <new>         # rename a branch
git switch <name>                 # switch to an existing branch
git switch -c <name>              # create AND switch in one step
git switch -                      # switch back to the previous branch
git checkout <name>                # older, does what switch does plus file restoration (ambiguous — see note)
git checkout <sha>                 # detach HEAD at a specific commit
```

**Why `switch` exists:** `git checkout` historically did two unrelated jobs — switching
branches *and* restoring individual files (`git checkout -- file.txt`). That overload was
a frequent source of "wait, did that just switch my branch or discard my edit?" mistakes.
Git 2.23+ split it into `git switch` (branches) and `git restore` (files) specifically to
remove that ambiguity. Both still work; `switch`/`restore` are simply clearer, and what
you'll see recommended in newer team style guides.

## 4. Hands-on lab

**Step 1 — Create and switch to a feature branch**

```bash
git switch -c feature/add-greeting
git branch
```
Expected:
```
* feature/add-greeting
  main
```
The `*` marks your current branch.

**Step 2 — Make a commit only on this branch**

```bash
echo "def greet(): return 'hello'" > greet.py
git add greet.py
git commit -m "Add greet function"
git log --oneline --graph --all
```
Expected: a graph showing `feature/add-greeting` one commit ahead of `main`, both
branches visible.

**Step 3 — Switch back and confirm main is unaffected**

```bash
git switch main
ls
```
Expected: `greet.py` is **gone** from the working directory — it only exists on
`feature/add-greeting`. This is the concrete proof that branches isolate work.

**Step 4 — Switch back**

```bash
git switch feature/add-greeting
ls
```
Expected: `greet.py` reappears.

**Step 5 — Deliberately detach HEAD**

```bash
git log --oneline              # note the SHA of the first commit on this branch's history
git checkout <that-sha>
```
Expected:
```
Note: switching to '<sha>'.

You are in 'detached HEAD' state...
```
Git's warning message here is worth actually reading once — it tells you exactly what
you're allowed to do (look around, make experimental commits) and how to get back
(`git switch -`).

## 5. Break it on purpose

Make a commit while detached, then "lose" it by switching away without saving it:

```bash
# still detached from Step 5 above
echo "experimental change" > scratch.txt
git add scratch.txt
git commit -m "Experimental commit while detached"
git log --oneline -1     # note this SHA — call it <lost-sha>
git switch main
git log --oneline --all
```
Expected: `<lost-sha>` does **not** appear in `--all` output anymore — it's unreachable
from any branch. It's not deleted yet (Git's garbage collector hasn't run), just orphaned.

**Recover it:**
```bash
git switch -c rescued-work <lost-sha>
git log --oneline
```
Expected: your "lost" commit is now the tip of a real branch called `rescued-work` — fully
recovered. This is the single most important detached-HEAD lesson: **the fix is always
"create a branch pointing at the commit before you switch away."** If you forget and
already switched away, `git reflog` (Module 07) finds it too.

Clean up:
```bash
git branch -D rescued-work
git switch feature/add-greeting
```

## 6. Check yourself

1. What actually happens on disk when you run `git branch new-feature` — does it copy
   any files?
2. What's the practical difference between `git switch` and `git checkout` for changing
   branches?
3. If you commit while in detached HEAD and then switch to `main`, is that commit deleted
   immediately?
4. What's the one command that saves work made in detached HEAD before it becomes
   unreachable?

<details>
<summary>Answers</summary>

1. No file copying — it creates a new 40-byte ref file pointing at the current commit SHA.
   Nothing about your working directory changes until you actually switch to it.
2. `switch` only changes branches (and can create one with `-c`); `checkout` does that
   *and* can restore individual files, which is the ambiguity `switch` was created to
   remove. For branch switching, they behave the same.
3. No — it's unreachable (not pointed to by any branch/tag), but the object still exists
   until Git's garbage collection eventually cleans up unreferenced objects, which is why
   `reflog` can find and recover it in the meantime.
4. `git switch -c <new-branch-name>` (or `git branch <name>` then switch to it) while
   still on that detached commit, before switching away.

</details>

## 7. What a senior would say in review

Detached HEAD panic is a rite of passage — the senior move isn't avoiding it, it's staying
calm: nothing is deleted, `git branch <name>` right where you are saves it every time. The
other thing worth internalizing: `git branch -d` (lowercase) refuses to delete a branch
with unmerged commits — that safety net exists on purpose. If you ever find yourself
reaching for `-D` (force), pause and confirm you actually meant to discard that work,
not just tidy up a merged branch.

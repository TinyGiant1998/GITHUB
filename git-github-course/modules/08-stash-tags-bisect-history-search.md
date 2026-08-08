# Module 08 — Stash, Tags, Bisect, and History Search

## 1. What this solves

Four separate everyday problems: "I need to switch branches but I'm mid-change and not
ready to commit" (stash); "I need to mark this exact commit as a release" (tags); "this
bug exists somewhere in the last 200 commits and I don't want to check them one by one"
(bisect); "who wrote this line and why, and when did this specific string get added or
removed anywhere in history" (blame / pickaxe).

## 2. Mental model

**Stash** is a temporary, local-only shelf for uncommitted changes — it takes your
working directory + staging area state and tucks it away, restoring a clean working
directory, so you can switch context and come back later.

```
Working dir (dirty) → git stash → Working dir (clean, matches HEAD)
                                    stash@{0} holds the dirty state

... switch branches, do other work ...

git stash pop → dirty state reapplied, stash entry removed
```

**Tags** are refs like branches, but they don't move. A branch pointer advances every
commit; a tag marks one specific commit forever (barring deliberate deletion/recreation).

```
Annotated tag (recommended for releases):
  a real Git object — stores tagger, date, message, can be signed
Lightweight tag:
  just a name pointing at a commit, no extra metadata — like a branch that never moves
```

**Bisect** does binary search across commit history: you tell Git one commit that's known
good and one that's known bad, and it checks out the midpoint for you to test, repeatedly
narrowing down until it identifies the exact commit that introduced a regression.

**Pickaxe** (`log -S`) searches history for commits where a specific *string* was added or
removed — different from `git log --follow`, which tracks a *file's* history across
renames.

## 3. The commands

```bash
git stash                        # shelve current changes (tracked files)
git stash push -u                 # also include untracked files
git stash list                     # see all stashed entries
git stash show -p stash@{0}         # preview what's in a stash
git stash pop                        # reapply the most recent stash AND remove it from the list
git stash apply                       # reapply without removing (useful to apply to multiple branches)
git stash drop stash@{0}               # delete a specific stash entry without applying it

git tag                                 # list tags
git tag v1.0.0                           # lightweight tag on current commit
git tag -a v1.0.0 -m "Release 1.0.0"      # annotated tag (recommended)
git tag -a v1.0.0 <sha> -m "message"        # annotated tag on a specific past commit
git push origin v1.0.0                       # tags aren't pushed automatically — push explicitly
git push origin --tags                        # push all local tags at once

git bisect start                               # begin a bisect session
git bisect bad                                   # mark current commit as bad (default: HEAD)
git bisect good <sha>                             # mark a known-good commit
git bisect good / git bisect bad                   # after testing each checkout Git gives you
git bisect reset                                     # end the session, return to original branch

git blame <file>                                      # who last changed each line, and in which commit
git log -S"search string"                              # commits that added/removed this exact string
git log --follow <file>                                 # file history across renames
```

## 4. Hands-on lab

**Step 1 — Stash mid-work**

```bash
git switch main
echo "half-finished feature" > wip.txt
git add wip.txt
```
Now you're asked to urgently fix something else on `main`, but you're not ready to commit:
```bash
git stash
git status
```
Expected: clean working directory — `wip.txt` isn't even untracked anymore, it's shelved.

```bash
git stash list
```
Expected:
```
stash@{0}: WIP on main: a1b2c3d Add article draft
```

**Step 2 — Do the urgent fix, then restore your stash**

```bash
echo "urgent hotfix" > hotfix.txt
git add hotfix.txt
git commit -m "Urgent hotfix"
git stash pop
git status
```
Expected: `wip.txt` is back, staged exactly as you left it, and the stash list is now
empty.

**Step 3 — Tag a release**

```bash
git add .
git commit -m "Finish wip feature" --allow-empty-message -m "wip"
git tag -a v0.1.0 -m "First practice release"
git push origin v0.1.0
git tag
```
Expected: `v0.1.0` listed locally and visible on GitHub under the repo's "Tags" /
"Releases" section.

**Step 4 — Bisect a deliberately broken history**

Build a small history with one commit that introduces a "bug" (a string a test would
catch):
```bash
git switch -c bisect-practice
for i in 1 2 3; do
  echo "safe line $i" >> app.txt
  git add app.txt
  git commit -m "Safe commit $i"
done
echo "BUG: broken_flag=true" >> app.txt
git add app.txt
git commit -m "Introduce a bug"
for i in 4 5 6; do
  echo "safe line $i" >> app.txt
  git add app.txt
  git commit -m "Safe commit $i"
done
```

Now bisect for it as if you didn't know which commit was bad:
```bash
git bisect start
git bisect bad HEAD
git bisect good HEAD~7
```
Expected: Git checks out a midpoint commit and prints something like:
```
Bisecting: 3 revisions left to test after this (roughly 2 steps)
```
At each step, check the file and tell Git:
```bash
grep -q "BUG" app.txt && git bisect bad || git bisect good
```
Repeat until Git announces the culprit:
```
<sha> is the first bad commit
```
```bash
git bisect reset
```

**Step 5 — blame and pickaxe**

```bash
git blame app.txt
```
Expected: each line prefixed with the SHA, author, and date of the commit that last
touched it.

```bash
git log -S"broken_flag" --oneline
```
Expected: exactly the one commit where that string was introduced — even though
`git log app.txt` alone wouldn't tell you *which line* or *which specific change*
mattered.

## 5. Break it on purpose

Pop a stash into a conflict, and lose track of a stash on purpose to prove it isn't gone:

```bash
git switch main
echo "line A" > conflict-test.txt
git add conflict-test.txt
git commit -m "Add conflict-test.txt with line A"
echo "stashed edit" > conflict-test.txt
git stash
echo "line B, committed differently" > conflict-test.txt
git add conflict-test.txt
git commit -m "Change conflict-test.txt to line B"
git stash pop
```
Expected:
```
CONFLICT (content): Merge conflict in conflict-test.txt
```
Resolve it like any conflict — edit, remove markers, then:
```bash
git add conflict-test.txt
```
Note: after a conflicted `stash pop`, the stash entry is **kept** (not auto-dropped, since
the apply didn't cleanly succeed) — check `git stash list` to confirm, and `git stash
drop` manually once you're satisfied the resolution captured everything.

## 6. Check yourself

1. What's the difference between `git stash pop` and `git stash apply`?
2. Why use an annotated tag instead of a lightweight one for a release?
3. What two pieces of information does `git bisect` need from you before it starts
   narrowing things down?
4. What's the difference between `git log -S"text"` and `git log --follow file.txt`?
5. If a `git stash pop` conflicts, is the stash entry removed automatically?

<details>
<summary>Answers</summary>

1. `pop` applies the stash and then deletes it from the stash list; `apply` applies it but
   leaves it in the list, useful if you want to apply the same stashed changes to more
   than one branch.
2. Annotated tags are full Git objects — they store a message, tagger name, and date, and
   can be GPG-signed; lightweight tags are just a name pointing at a commit with no
   metadata, more like a bookmark than a real release marker.
3. One commit known to be "good" (bug not present) and one known to be "bad" (bug
   present, usually `HEAD`) — bisect narrows the range between them.
4. `-S"text"` searches for commits where a specific *string* was added or removed,
   anywhere, regardless of file. `--follow` tracks one specific *file's* history across
   renames, showing all changes to it regardless of what changed.
5. No — if the pop results in a conflict, the stash entry is kept in the list so you don't
   lose it; you drop it manually once you're sure the resolution is complete.

</details>

## 7. What a senior would say in review

Tags matter more than they seem early on — a repo with clean, annotated version tags is
how you (and everyone else) find "what was actually in production on March 3rd" months
later, especially paired with GitHub Releases and changelogs (Module 18). Bisect is a
genuinely underused tool — reaching for it on a "somewhere in the last month this broke"
bug, instead of manually guessing which commit, is a visible sign of someone who's
comfortable with Git as a debugging tool, not just a version-saving one.

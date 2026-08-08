# Module 05 — Merging & Conflicts (Full Module)

## 1. What this solves

Merging is how independent work — yours and everyone else's — gets combined back into one
history. Most merges are silent and automatic. Conflicts happen when two branches changed
the *same lines* differently, and Git genuinely cannot guess which version you want. Every
engineer resolves conflicts regularly; the skill isn't avoiding them, it's resolving them
calmly and correctly without losing anyone's work.

## 2. Mental model

**Fast-forward merge**: if the target branch (`main`) hasn't moved since you branched off,
merging is just moving `main`'s pointer forward to your branch's tip. No new commit,
no real "merge" happens — it's just catching up.

```
Before:                          After (fast-forward):
main            feature           main ─────────────┐
 |                |                                  v
 v                v                                 C3
C1 ← C2 ← C3                     C1 ← C2 ← C3  ← main now points here too
```

**Three-way merge**: if `main` *has* moved (someone else merged something), Git creates a
new **merge commit** with two parents, combining both histories.

```
Before:                                After (three-way merge):
main         feature                   main
 |             |                        |
 v             v                        v
C1 ← C2 ← C4  (main moved)             C1 ← C2 ← C4 ←──── M (merge commit)
        \                                       \        /
         C3 (feature)                            C3 ────┘
                                        M has two parents: C4 and C3
```

`--no-ff` forces a three-way merge (a real merge commit) even when a fast-forward would
be possible — some teams require this because it preserves the fact that a feature branch
existed at all, which a fast-forward silently erases from the graph.

**Merge conflicts** happen mid three-way-merge when the *same region* of a file differs
between the two branches being combined, and Git can't auto-resolve. Git pauses, writes
conflict markers into the file, and waits for you.

## 3. The commands

```bash
git merge <branch>              # merge <branch> into your current branch
git merge --no-ff <branch>       # force a merge commit even if fast-forward is possible
git merge --abort                 # bail out of a conflicted merge entirely, back to pre-merge state
git status                        # during a conflict: lists which files are still conflicted
git diff                          # during a conflict: shows conflict markers inline
git checkout --ours <file>         # resolve one file by taking YOUR branch's version entirely
git checkout --theirs <file>       # resolve one file by taking the OTHER branch's version entirely
git add <file>                     # mark a conflict as resolved (after manual edit or --ours/--theirs)
git commit                         # complete the merge once all conflicts are resolved and staged
git mergetool                      # launch a configured visual merge tool
```

Conflict markers, exactly as they appear in a file:
```
<<<<<<< HEAD
your branch's version of this section
=======
the other branch's version of this section
>>>>>>> feature-branch-name
```
Everything between `<<<<<<< HEAD` and `=======` is your current branch. Everything between
`=======` and `>>>>>>> branch-name` is the branch being merged in. You edit the file down
to what it *should* actually say, deleting the markers entirely.

## 4. Hands-on lab

**Step 1 — Set up two branches that will conflict**

```bash
git switch main
echo "Welcome to the project." > INTRO.md
git add INTRO.md
git commit -m "Add intro file"
git push -u origin main
```

**Step 2 — Branch A changes line 1**

```bash
git switch -c update-intro-formal
echo "Welcome to this software project." > INTRO.md
git add INTRO.md
git commit -m "Make intro more formal"
```

**Step 3 — Branch B changes the same line, differently**

```bash
git switch main
git switch -c update-intro-casual
echo "Hey! Welcome aboard." > INTRO.md
git add INTRO.md
git commit -m "Make intro more casual"
git switch main
git merge update-intro-casual
```
Expected: fast-forward or a clean merge (main hadn't moved) —
```
Updating a1b2c3d..e4f5g6h
Fast-forward
 INTRO.md | 2 +-
```

**Step 4 — Now merge the other branch and hit the conflict**

```bash
git merge update-intro-formal
```
Expected:
```
Auto-merging INTRO.md
CONFLICT (content): Merge conflict in INTRO.md
Automatic merge failed; fix conflicts and then commit the result.
```

**Step 5 — Look at the conflict**

```bash
git status
```
Expected:
```
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   INTRO.md
```

```bash
cat INTRO.md
```
Expected:
```
<<<<<<< HEAD
Hey! Welcome aboard.
=======
Welcome to this software project.
>>>>>>> update-intro-formal
```

**Step 6 — Resolve by hand**

Edit `INTRO.md` to whatever you decide is correct — e.g., pick one, blend both, or write
something new — and remove the markers entirely:
```
Welcome to the project — glad to have you here.
```
```bash
git add INTRO.md
git commit
```
Git pre-fills a merge commit message; accept it or edit, then save.

**Step 7 — Confirm the merge commit has two parents**

```bash
git log --oneline --graph -5
```
Expected: a graph with a visible fork-and-join shape around your merge commit.

## 5. Break it on purpose

**5a — Resolving in VS Code:** Open the repo in VS Code during an active conflict (redo
steps 2–5 with new branches/content if needed) — VS Code shows inline buttons: "Accept
Current Change," "Accept Incoming Change," "Accept Both Changes," "Compare Changes." This
is the same conflict-marker resolution, just with a UI. Try it once so you recognize it.

**5b — --ours / --theirs shortcuts:** Recreate the conflict from steps 2-5, then instead
of hand-editing:
```bash
git checkout --ours INTRO.md    # take your (HEAD's) version entirely, discard theirs
git add INTRO.md
git commit
```
Use this when you know an *entire file* should just be one side's version — not for
partial merges where you actually want pieces of both (that still needs manual editing).

**5c — Abort and retry:** Recreate the conflict once more, then bail out entirely:
```bash
git merge --abort
git status
```
Expected: back to a clean pre-merge state, as if you'd never run `git merge`. This is
your safety valve any time a conflict resolution starts going sideways — abort, breathe,
retry.

**5d — mergetool:** If you have one configured (`git config merge.tool`), try:
```bash
git mergetool
```
It opens a three-pane visual diff (yours / theirs / result) per conflicted file.

## 6. Check yourself

1. What determines whether a merge is a fast-forward or creates a merge commit?
2. In a conflict, which side is `HEAD` and which is the "incoming" branch?
3. When would `git checkout --ours` be the wrong tool, even though it "resolves" the
   conflict?
4. What does `git merge --abort` actually undo?
5. Why might a team require `--no-ff` even when a fast-forward would work fine?

<details>
<summary>Answers</summary>

1. Whether the target branch (the one you're merging *into*) has moved since the branch
   being merged diverged from it. If it hasn't moved, fast-forward is possible; if it has,
   a three-way merge commit is required.
2. `HEAD` is always your current branch (the one you ran `git merge` from). The other
   name after `>>>>>>>` is the branch you're merging in.
3. When the conflict is a *partial* overlap — some lines should come from each side —
   `--ours`/`--theirs` throws away the whole other file's changes, not just the
   conflicting lines, which can silently drop real work.
4. It returns your working directory, staging area, and branch pointer to exactly the
   state before `git merge` was run — the merge attempt is fully undone, conflict markers
   and all.
5. To keep a visible record in the commit graph that a feature branch existed and was
   integrated deliberately — a fast-forward makes it look like the work happened linearly
   on `main`, erasing that structure. This is a team convention, not a Git requirement.

</details>

## 7. What a senior would say in review

A merge commit with an unresolved-looking result (leftover conflict markers, or content
from both sides duplicated because someone panicked and kept everything) is one of the
fastest ways to get a PR sent back. The judgment call that matters: read *both* sides
before resolving — don't reflexively take "ours" just because it's less friction. And if
a conflict resolution genuinely isn't obvious (you don't understand what the other
change was for), ask the person who wrote it rather than guessing — that's a completely
normal Slack message on any team, not a sign you're behind.

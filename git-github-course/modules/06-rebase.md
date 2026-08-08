# Module 06 — Rebase

## 1. What this solves

Merging preserves exactly what happened, including every messy "wip", "fix typo", "actually
fix typo" commit along the way. Rebase lets you rewrite your branch's history into a clean,
linear story before anyone else sees it — squashing noise, reordering, rewriting messages.
Teams that require clean history before merge are asking for rebase; teams that don't care
often skip it. Both are valid — this module gives you the tool either way.

## 2. Mental model

Merge combines two histories by creating a new commit with two parents. Rebase instead
**replays** your branch's commits, one by one, on top of a new base — as if you'd started
your work later than you actually did. The commits are literally recreated with new SHAs.

```
Before rebase:
main:     C1 ← C2 ← C4
                \
feature:         C3 ← C5     (branched off before C4 existed)

git switch feature
git rebase main

After:
main:     C1 ← C2 ← C4
                       \
feature:                C3' ← C5'    (recreated, now built on top of C4)
```

Note `C3'` and `C5'` — new SHAs, not the same commits. This is the entire reason rebase
is dangerous on shared history: anyone who already has the *old* `C3`/`C5` now has commits
that no longer exist on the branch after you rebase and push.

**Interactive rebase** (`git rebase -i`) opens an editable list of your commits, letting
you choose an action per commit:

```
pick a1b2c3d Add login form
pick e4f5g6h fix typo
pick h7i8j9k Add login validation
pick k1l2m3n oops forgot semicolon

# Commands:
# p, pick   = use commit as-is
# r, reword = use commit, edit the message
# s, squash = combine with previous commit, keep both messages
# f, fixup  = combine with previous commit, discard this message
# d, drop   = remove commit entirely
# (reordering lines reorders the commits)
```

## 3. The commands

```bash
git rebase <branch>              # replay current branch's commits on top of <branch>
git rebase -i <branch>            # interactive rebase — edit/squash/reorder/drop commits
git rebase -i HEAD~4               # interactive rebase over just the last 4 commits
git rebase --continue              # after resolving a conflict mid-rebase, proceed
git rebase --abort                  # bail out entirely, restore pre-rebase state
git rebase --skip                   # skip the current commit entirely (rare, be careful)
git pull --rebase                   # fetch + rebase your local commits on top, instead of merging
git push --force-with-lease          # required after rebasing already-pushed commits (see Module 09)
```

Splitting a commit (inside interactive rebase): mark it `edit` instead of `pick`, then
when rebase pauses on it:
```bash
git reset HEAD~1        # un-commit it, keep changes staged... actually unstaged
git add -p                # stage part of the change
git commit -m "First half"
git add .
git commit -m "Second half"
git rebase --continue
```

## 4. Hands-on lab

**Step 1 — Make a messy branch on purpose**

```bash
git switch main
git switch -c feature/login
echo "form html" > login.html
git add login.html
git commit -m "wip"
echo "form html v2" > login.html
git add login.html
git commit -m "fix typo"
echo "validation logic" > validate.js
git add validate.js
git commit -m "add validation"
echo "more validation" >> validate.js
git add validate.js
git commit -m "oops forgot something"
git log --oneline
```
Expected: 4 messy commits, exactly the kind of history rebase is meant to clean up.

**Step 2 — Interactive rebase to clean it up**

```bash
git rebase -i main
```
An editor opens with the 4 `pick` lines. Change it to:
```
pick a1b2c3d wip
fixup e4f5g6h fix typo
pick h7i8j9k add validation
fixup k1l2m3n oops forgot something
```
Save and close. Expected output:
```
Successfully rebased and updated refs/heads/feature/login.
```
```bash
git log --oneline
```
Expected: 2 clean commits instead of 4 — `wip` absorbed the typo fix, `add validation`
absorbed the follow-up fix.

**Step 3 — Reword the remaining messy message**

```bash
git rebase -i main
```
Change `pick` to `reword` on the `wip` line, save. A second editor opens for the message —
change it to `Add login form markup`. Save.
```bash
git log --oneline
```
Expected: both commits now have clear, professional messages.

## 5. Break it on purpose

**5a — Rebase conflict, resolve, continue:**

```bash
git switch main
echo "main moved on" >> INTRO.md
git add INTRO.md
git commit -m "Update intro on main"
git switch feature/login
git rebase main
```
If `login.html`/`validate.js` don't touch `INTRO.md`, this succeeds cleanly — force a
real conflict instead:
```bash
git switch main
echo "main version of validation config" > validate.js
git add validate.js
git commit -m "Add validation config on main"
git switch feature/login
git rebase main
```
Expected:
```
CONFLICT (add/add): Merge conflict in validate.js
error: could not apply h7i8j9k... add validation
```
Resolve exactly like a merge conflict — edit the file, remove markers, then:
```bash
git add validate.js
git rebase --continue
```
If more commits in the replay also conflict, repeat resolve → add → continue for each.

**5b — The golden rule, broken on purpose (safely, on your own repo):**

The rule: **never rebase commits that other people have already pulled/based work on.**
Simulate why, using a second local clone as a "teammate":

```bash
cd ..
git clone git-course-practice teammate-clone
cd teammate-clone
git switch -c feature/login origin/feature/login 2>/dev/null || echo "push feature/login first from the original clone"
```
(Push `feature/login` from your main clone first if the branch isn't on GitHub yet:
`cd ../git-course-practice && git push -u origin feature/login`, then retry the clone
step above.)

Now, back in your **original** clone, rebase and force-push:
```bash
cd ../git-course-practice
git rebase -i main    # reorder or reword something, creating new SHAs
git push --force-with-lease
```

Then, in the **teammate-clone**, try to pull normally:
```bash
cd ../teammate-clone
git pull
```
Expected: a confusing divergent-branches situation, or a merge of old-and-new versions of
the same logical commits — because the teammate's local commits point at SHAs that no
longer exist on the remote. This is the exact mess the golden rule prevents. Recovery, if
this happens for real: the teammate should NOT merge; they should back up any local-only
work, then reset their branch to match the rebased remote:
```bash
git fetch origin
git reset --hard origin/feature/login
```
This discards their local version of those commits — which is fine here (nothing of value
was local-only), but would be destructive on a real shared branch, which is exactly why
you coordinate before rebasing anything already pushed and shared.

Clean up the extra clone:
```bash
cd ..
rm -rf teammate-clone
```

## 6. Check yourself

1. Does rebase preserve the original commit SHAs, or create new ones?
2. What's the practical difference between `squash` and `fixup` in an interactive rebase?
3. Why is rebasing a branch only you are working on always safe?
4. What's the actual harm in rebasing a branch a teammate has already pulled?
5. When would you reach for `git rebase --abort` vs resolving and continuing?

<details>
<summary>Answers</summary>

1. New SHAs — every replayed commit is a genuinely new object, even if the content is
   identical, because its parent commit is different.
2. Both combine a commit into the previous one. `squash` keeps both commit messages and
   lets you edit the combined result. `fixup` discards the message of the commit being
   folded in entirely, keeping only the earlier commit's message — use it for "oops, forgot
   a semicolon"-type follow-ups with no message worth keeping.
3. Because no one else has based any work on the old SHAs — there's nothing to become
   inconsistent when you replace them.
4. Their local branch still points at the old SHAs. After you force-push the rebased
   (new-SHA) version, a normal `git pull` tries to reconcile two histories that Git sees as
   unrelated-looking duplicate work, often producing a tangled merge or requiring a
   destructive reset on their end.
5. Abort if the conflicts are numerous/confusing enough that starting over (maybe with a
   different strategy, or after syncing up with a teammate about what changed) is safer
   than pushing through blind. Continue when you understand each conflict and have
   resolved it correctly.

</details>

## 7. What a senior would say in review

The golden rule ("never rebase shared history") is the one non-negotiable rule in this
whole module — everything else about merge-vs-rebase is team preference. A senior will
have opinions about squashing "wip" commits before opening a PR (many like it, it makes
review easier) but will be quite firm about not rebasing a branch that someone else has
already pulled from, without a heads-up in chat first. When in doubt on someone else's
branch: ask before you rebase, not after.

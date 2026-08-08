# Module 09 — Remotes: fetch, pull, push

## 1. What this solves

Up to now, everything has been local. Real work means syncing with GitHub and with
teammates constantly. This module is where "why is my branch behind," "why did my pull
just create a weird merge commit," and "how do I safely overwrite a branch I own" get
answered concretely.

## 2. Mental model

Your local repo keeps a **read-only cached copy** of the remote's branches, under
`refs/remotes/origin/*`. `git fetch` updates that cache; it never touches your working
directory or local branches. `git pull` is fetch + a merge (or rebase) into your current
branch, in one step.

```
origin/main  →  Git's local cache of what main looks like on GitHub
                 (only updated by fetch/pull, not by your local commits)

main         →  your actual local branch
                 (only updated by your own commits, or by merging/rebasing origin/main in)
```

```
git fetch:
  origin/main  gets updated to match GitHub
  main         unchanged — you now KNOW you're behind, but haven't acted on it

git pull:
  = git fetch  (update origin/main)
  + git merge origin/main   (or, with --rebase, git rebase origin/main)
  → your local main is updated too
```

Why `pull --rebase` is often preferred: plain `pull` creates a merge commit every time
your local branch and the remote diverged even slightly (extremely common with a small
team pushing frequently) — cluttering history with "Merge branch 'main' of ..." commits
that carry no real information. `pull --rebase` replays your local commits on top of the
fetched remote instead, keeping history linear.

## 3. The commands

```bash
git remote -v                          # list remotes and their URLs
git remote add upstream <url>            # add a second remote (common name for a fork's source)
git remote set-url origin <url>            # change origin's URL (e.g., switch HTTPS to SSH)
git fetch origin                             # update origin/* refs, don't touch local branches
git fetch --prune                              # also remove local refs to branches deleted on the remote
git pull                                        # fetch + merge
git pull --rebase                                # fetch + rebase (often set as default, see below)
git config --global pull.rebase true               # make --rebase the default for all pulls
git push                                            # push current branch to its tracked upstream
git push -u origin <branch>                          # push AND set upstream tracking (first push of a new branch)
git push --force-with-lease                            # force-push, but refuses if remote has commits you haven't seen
git push --force                                         # force-push unconditionally — avoid, see below
git branch -vv                                            # show local branches + their tracked remote + ahead/behind counts
```

**Why `--force-with-lease` always, not `--force`:** plain `--force` overwrites whatever is
on the remote, full stop — including a colleague's commit that landed there five seconds
before your push, which you never fetched and don't know exists. `--force-with-lease`
checks that the remote branch is still exactly where *you last saw it* before allowing the
force-push; if someone else pushed in between, it refuses and tells you to fetch first.
Same destructive power when you actually need it, with a safety check against clobbering
someone else's work you didn't know about.

## 4. Hands-on lab

**Step 1 — Inspect your remote**

```bash
cd git-course-practice
git remote -v
```
Expected:
```
origin  https://github.com/<you>/git-course-practice.git (fetch)
origin  https://github.com/<you>/git-course-practice.git (push)
```

**Step 2 — Simulate a teammate's push using a second clone**

```bash
cd ..
git clone git-course-practice teammate-sim
cd teammate-sim
echo "teammate's change" > teammate-file.txt
git add teammate-file.txt
git commit -m "Add file from simulated teammate"
git push
cd ../git-course-practice
```

**Step 3 — See that your local main doesn't know yet**

```bash
git branch -vv
ls
```
Expected: `teammate-file.txt` is **not** in your working directory or `git log` — your
local repo has no idea it exists yet, because you haven't fetched.

**Step 4 — Fetch, and observe the gap before acting on it**

```bash
git fetch origin
git log --oneline main..origin/main
```
Expected: shows the teammate's commit — this is the "you're behind" list, without having
touched your branch yet.

**Step 5 — Pull it in**

```bash
git pull
ls
```
Expected: `teammate-file.txt` now appears locally.

**Step 6 — Set pull.rebase and see the difference**

```bash
git config pull.rebase true
```
Make a local commit, then simulate another teammate push in parallel:
```bash
echo "my local change" > my-file.txt
git add my-file.txt
git commit -m "My local change"
cd ../teammate-sim
git pull
echo "second teammate change" > teammate-file2.txt
git add teammate-file2.txt
git commit -m "Second simulated teammate commit"
git push
cd ../git-course-practice
git pull
git log --oneline --graph -5
```
Expected: a **linear** history — your commit replayed on top of the teammate's, no merge
commit, because `pull.rebase` was set.

## 5. Break it on purpose

**5a — force-push over a colleague's work, and get blocked by --force-with-lease:**

```bash
cd ../teammate-sim
echo "teammate's urgent fix" > urgent.txt
git add urgent.txt
git commit -m "Teammate's urgent fix"
git push
cd ../git-course-practice
# deliberately DON'T fetch first — simulate not knowing about the urgent fix
git rebase -i HEAD~2    # reword or reorder something to force new SHAs
git push --force-with-lease
```
Expected:
```
! [rejected]        main -> main (stale info)
error: failed to push some refs...
```
This is exactly the protection working — `--force-with-lease` noticed the remote moved
since you last fetched and refused. Recover correctly:
```bash
git fetch origin
git log --oneline main..origin/main    # see what you were about to overwrite
git rebase origin/main                   # or merge, depending on team convention
git push
```

**5b — What plain --force would have done:** don't actually run this against shared work,
but understand the counterfactual — `git push --force` in the same situation would have
succeeded, silently overwriting the teammate's urgent fix on the remote. Their local copy
would still have it, but anyone else pulling fresh would never see it, and reconciling
after the fact is exactly the confusing divergent-history mess from Module 06's golden-rule
exercise.

Clean up:
```bash
cd ..
rm -rf teammate-sim
cd git-course-practice
```

## 6. Check yourself

1. What's the difference between `git fetch` and `git pull`?
2. Why does `git pull --rebase` usually produce cleaner history than plain `git pull`?
3. What does `--force-with-lease` check before allowing a force-push, that plain
   `--force` doesn't?
4. What does `git branch -vv` tell you that `git branch` alone doesn't?
5. If `git push --force-with-lease` gets rejected, what should your very next command be?

<details>
<summary>Answers</summary>

1. `fetch` updates your local cache of the remote's branches (`origin/*`) without
   touching your own branches or working directory. `pull` does that, then also merges
   (or rebases) the fetched changes into your current branch.
2. Because it replays your local commits on top of the fetched remote instead of creating
   a merge commit every time histories diverged even slightly — which, with frequent
   small pushes on a team, is most of the time.
3. It checks that the remote branch is still at the same commit you last saw (fetched) —
   if someone else pushed since then, it refuses instead of blindly overwriting.
4. It shows which remote branch each local branch tracks, and how many commits
   ahead/behind it is — `git branch` alone just lists names.
5. `git fetch`, to see what actually changed on the remote before deciding how to
   reconcile it (rebase again, merge, or talk to whoever pushed).

</details>

## 7. What a senior would say in review

`--force-with-lease` should be muscle memory the instant `--force` crosses your mind —
there's essentially never a good reason to reach for unconditional force in team work.
The other real-world habit: `git fetch` liberally, all the time, costs nothing (it doesn't
touch your branches) and means you're never surprised by how far behind you are right
before you need to push or open a PR.

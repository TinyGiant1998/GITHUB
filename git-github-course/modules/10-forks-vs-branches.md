# Module 10 — Forks vs Branches

## 1. What this solves

Two different models exist for contributing to a repo, and using the wrong one confuses
everyone. Company teams almost always use **branches within one shared repo** (everyone
has push access, coordinates via PRs from branch to branch). Open-source projects almost
always use **forks** (you don't have push access to the original, so you copy it to your
own account, branch there, and PR back). Knowing which one you're in, and how to keep a
fork in sync, is a real day-one question the first time you contribute to something you
don't own.

## 2. Mental model

**Branches (company model):** one repo, one set of remotes, everyone pushes branches to
the same place. `origin` is the only remote you need.

```
github.com/company/app  (one repo)
  ├── main
  ├── feature/login       ← you push this directly to the shared repo
  └── feature/checkout    ← a teammate's branch, same repo
```

**Forks (OSS model):** you don't own the original repo, so GitHub gives you a full copy
under your account. You branch and push *there*, then open a PR from your fork back to
the original. Two remotes now matter:

```
your-username/some-oss-project   ← your fork ("origin" once you clone it)
original-owner/some-oss-project    ← the source of truth ("upstream", added manually)

git clone <your fork>              → origin = your fork
git remote add upstream <original>  → upstream = the real project
```

The fork doesn't auto-update when the original project moves forward — you have to
explicitly pull from `upstream` and push the result to your `origin` (your fork) to keep
it current.

## 3. The commands

```bash
git remote add upstream <original-repo-url>    # add the source project as a second remote
git fetch upstream                                # get upstream's latest branches
git switch main
git merge upstream/main                             # bring your fork's main up to date
# or, to keep it linear:
git rebase upstream/main
git push origin main                                  # push the updated main to YOUR fork
```

On GitHub itself: the "Sync fork" button in a fork's UI does the fetch+merge/rebase+push
sequence above for `main` automatically — worth knowing it exists, but understanding the
underlying commands means you're not stuck if the button isn't available (e.g., for a
branch other than the default).

## 4. Hands-on lab

Since forking requires an actual second repo to fork from, this lab uses a small public
practice project. (If your instructor/team has a specific practice repo for this, use that
instead — the mechanics are identical.)

**Step 1 — Fork a real repo**

On GitHub, find any small public repo (e.g., search for a "hello-world" style practice
repo, or use `octocat/Spoon-Knife`, GitHub's own fork-practice repo) and click **Fork**.

**Step 2 — Clone your fork, not the original**

```bash
cd ..
git clone https://github.com/<your-username>/Spoon-Knife.git
cd Spoon-Knife
git remote -v
```
Expected:
```
origin  https://github.com/<your-username>/Spoon-Knife.git (fetch)
origin  https://github.com/<your-username>/Spoon-Knife.git (push)
```
Only `origin` exists so far — pointing at *your* fork.

**Step 3 — Add upstream**

```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```
Expected: now both `origin` (your fork) and `upstream` (the original) are listed.

**Step 4 — Make a branch and a change, push to YOUR fork**

```bash
git switch -c practice-change
echo "my practice edit" >> index.html
git add index.html
git commit -m "Practice fork workflow"
git push -u origin practice-change
```

**Step 5 — Simulate upstream moving forward, then sync**

```bash
git fetch upstream
git log --oneline main..upstream/main
```
Expected: shows any commits on the original repo's `main` that you don't have yet
(there may be none, depending on the practice repo's activity — that's fine, the fetch
command still demonstrates the mechanism).

```bash
git switch main
git merge upstream/main
git push origin main
```
This is the fork-sync sequence: pull from the true source, push the result to your own
copy.

## 5. Break it on purpose

Let your fork's `main` drift out of sync on purpose, then discover the problem when
opening a PR:

```bash
# don't sync for a while — just work on your branch
git switch practice-change
echo "another change" >> index.html
git add index.html
git commit -m "More practice changes"
git push
```

If `upstream/main` has moved since your fork's `main` was last synced, a PR opened from
`practice-change` back to `octocat/Spoon-Knife:main` may show unrelated files as changed,
or a "this branch is out of date" warning on GitHub. The fix is exactly Step 5 above,
run *before* opening or updating the PR: sync your fork's `main` with `upstream`, then
rebase your feature branch onto the freshly-synced `main` (Module 06) before pushing
again.

## 6. Check yourself

1. In the fork model, what does `origin` point to, and what does `upstream` point to?
2. Why doesn't a fork update automatically when the original repo gets new commits?
3. When would a company team use forks instead of shared branches?
4. What's the practical difference between merging `upstream/main` into your fork's
   `main` vs rebasing onto it?

<details>
<summary>Answers</summary>

1. `origin` is your own copy (the fork) — where you push your branches. `upstream` is the
   original project — where you only ever fetch/pull from, never push directly (you
   don't have access to).
2. A fork is a genuinely separate repo on GitHub's servers; nothing links them
   automatically after the initial copy. Syncing is a manual (or button-triggered) fetch +
   merge/rebase + push, same as any other remote update.
3. Usually when contributors shouldn't have direct push access to the main repo — external
   contributors to an OSS project, or sometimes a large company restricting write access
   to a subset of trusted maintainers even internally.
4. Merging creates a merge commit recording the sync point; rebasing replays your commits
   on top of upstream's latest, keeping history linear — same tradeoff as Module 06,
   applied to keeping a fork current instead of combining feature branches.

</details>

## 7. What a senior would say in review

The most common fork mistake: opening a PR after weeks of work without ever syncing with
upstream, so the PR diff is polluted with dozens of unrelated upstream commits that
happened to land in between. Sync early, sync often — ideally before starting new work,
not just before opening the PR. On a company team, if you find yourself reaching for a
fork instead of just asking for repo access, that's usually a signal to check the
permissions model with someone rather than assume.

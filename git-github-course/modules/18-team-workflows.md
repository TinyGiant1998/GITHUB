# Module 18 — Team Workflows: Git Flow, GitHub Flow, Trunk-Based

## 1. What this solves

Every team needs an answer to: "where do I branch from, when do I merge, how do releases
happen, what happens for an urgent production fix?" Different answers suit different
teams (release cadence, deployment model, team size) — this module covers the three most
common patterns so you recognize which one a new team is using in your first week, rather
than assuming everyone works the way your last team did.

## 2. Mental model

**Git Flow** — the most structured, oldest of the three. Long-lived `main` (production)
and `develop` (integration) branches, plus short-lived `feature/*`, `release/*`, and
`hotfix/*` branches.

```
main:     ──●─────────────────────●───  (production releases only, tagged)
              \                   /
release/1.2:   ●───●───●────────●        (stabilize before release)
                    \
develop:      ──●────●────●────●────●──  (integration branch, always ahead of main)
                  \        /
feature/x:         ●──●──●
```

**GitHub Flow** — simpler: just `main` (always deployable) and short-lived feature
branches, merged via PR, deployed right after merge. No `develop`, no `release/*`.

```
main:     ──●───●───●───●───●──  (every merge is potentially deployed immediately)
              \       \
feature/x:     ●──●    \
feature/y:              ●──●
```

**Trunk-based development** — even simpler, favors very short-lived branches (often
merged within a day) or committing straight to `main` behind feature flags, avoiding long
divergence entirely. Common at high-deploy-frequency companies.

```
main:  ──●●●●●●●●●●●●●●●●──  (many small, frequent commits/merges, feature flags
                                gate incomplete work rather than long-lived branches)
```

**Which one you'll meet:** Git Flow suits teams with scheduled releases (e.g., mobile apps
with app-store review cycles). GitHub Flow suits continuously-deployed web apps — probably
the most common default for a small team. Trunk-based suits teams optimizing for very
high deploy frequency with strong feature-flag discipline. None of this is a Git rule —
it's entirely team convention, confirm it directly rather than assuming.

## 3. The commands / conventions

Git Flow branch naming (by convention, sometimes enforced by the `git-flow` tool):
```bash
git switch -c release/1.2.0 develop
# ... stabilize, bump version, fix release-blocking bugs only ...
git switch main
git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Release 1.2.0"
git switch develop
git merge --no-ff release/1.2.0
```

A hotfix — branch directly from the last production tag, not from `develop` (which may
have unreleased work you don't want to ship early):
```bash
git switch -c hotfix/critical-bug main
# ... fix ...
git switch main
git merge --no-ff hotfix/critical-bug
git tag -a v1.2.1 -m "Hotfix: critical bug"
git switch develop
git merge --no-ff hotfix/critical-bug     # bring the fix into develop too, so it isn't lost on the next release
```

## 4. Hands-on lab

**Step 1 — Set up a Git Flow-style structure**

```bash
git switch main
git pull
git switch -c develop
git push -u origin develop
```

**Step 2 — Feature work off develop**

```bash
git switch -c feature/user-profile develop
echo "profile page draft" > profile.txt
git add profile.txt
git commit -m "feat: add user profile draft"
git push -u origin feature/user-profile
```
Open a PR targeting `develop` (not `main`) — note you can change the PR's base branch
in GitHub's UI dropdown if it defaults to `main`.

**Step 3 — Merge into develop, then cut a release branch**

Merge the PR (any strategy). Then:
```bash
git switch develop
git pull
git switch -c release/1.0.0
echo "1.0.0" > VERSION
git add VERSION
git commit -m "chore: bump version to 1.0.0"
git push -u origin release/1.0.0
```

**Step 4 — Ship the release**

```bash
git switch main
git pull
git merge --no-ff release/1.0.0
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin main --tags
```

**Step 5 — Sync develop with the release branch too**

```bash
git switch develop
git merge --no-ff release/1.0.0
git push
```
This step matters: without it, the version bump commit only exists on `main`, and
`develop` silently diverges from what was actually shipped.

**Step 6 — A real hotfix**

```bash
git switch main
git switch -c hotfix/urgent-typo main
echo "corrected text" > urgent-fix.txt
git add urgent-fix.txt
git commit -m "fix: urgent typo in production"
git switch main
git merge --no-ff hotfix/urgent-typo
git tag -a v1.0.1 -m "Hotfix: urgent typo"
git push origin main --tags
git switch develop
git merge --no-ff hotfix/urgent-typo
git push
```

**Step 7 — Contrast with GitHub Flow, simply**

```bash
git switch main
git pull
git switch -c feature/quick-fix
echo "quick fix" > quick.txt
git add quick.txt
git commit -m "fix: quick fix, deployed straight after merge"
git push -u origin feature/quick-fix
```
Open a PR straight to `main` — no `develop`, no `release/*`. This is the entire GitHub
Flow model: `main` is always deployable, and every merge to it is a candidate for
immediate deployment.

## 5. Break it on purpose

Forget to sync `develop` after a hotfix, and watch the fix get silently reverted on the
next release:

```bash
git switch main
git switch -c hotfix/forgotten-sync main
echo "critical fix, NOT synced to develop" > forgotten.txt
git add forgotten.txt
git commit -m "fix: critical bug (deliberately not syncing to develop)"
git switch main
git merge --no-ff hotfix/forgotten-sync
git tag -a v1.0.2 -m "Hotfix without develop sync"
git push origin main --tags
# deliberately SKIP: git switch develop && git merge --no-ff hotfix/forgotten-sync
```
Now cut the next release from `develop`, which never received the fix:
```bash
git switch develop
git switch -c release/1.1.0
git switch main
git merge --no-ff release/1.1.0
git tag -a v1.1.0 -m "Release 1.1.0"
```
Check whether `forgotten.txt` exists on `main` after this release merge — if `develop`
and the release branch never had the hotfix, this next release can ship without it, or
worse, a later `develop` → `main` merge can look like it's *reverting* the hotfix (since
main has it, but develop's history doesn't). This is the exact real-world failure mode
Git Flow requires discipline to avoid: **always sync hotfixes back into develop**,
immediately, not "eventually."

## 6. Check yourself

1. In Git Flow, why does a hotfix branch from `main`/production, not from `develop`?
2. What's the core difference in philosophy between GitHub Flow and Git Flow?
3. What does trunk-based development rely on instead of long-lived feature branches, to
   avoid shipping incomplete work?
4. What breaks if a hotfix is merged into `main` but never merged back into `develop`?

<details>
<summary>Answers</summary>

1. Because `develop` may contain unreleased, unfinished work — branching a hotfix from
   there risks accidentally shipping unfinished features into a fix that's meant to be
   narrow and urgent. Branching from `main`/the last release tag guarantees the hotfix
   only contains the fix itself.
2. Git Flow assumes scheduled, batched releases with a stabilization period (`release/*`
   branches); GitHub Flow assumes `main` is always deployable and every merge can go out
   immediately — no separate integration or release branch layer.
3. Feature flags — code for incomplete features is merged to `main` but gated behind a
   flag that's off in production, so `main` stays deployable at all times even while
   containing unfinished work.
4. The next release cut from `develop` won't include that fix — worse, a later merge from
   `develop` back into `main` can look like it's reverting the hotfix, since `develop`'s
   history never diverged to include it.

</details>

## 7. What a senior would say in review

The workflow itself is a team decision you should ask about explicitly in week one rather
than infer — "do we use Git Flow, GitHub Flow, or something else, and where do hotfixes
branch from?" is a completely normal onboarding question. What's not optional in any of
these models: if a hotfix happens, syncing it back into whatever the "next release" branch
is happens immediately, the same day — not as a follow-up task that's easy to forget once
the fire is out.

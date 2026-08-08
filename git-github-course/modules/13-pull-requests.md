# Module 13 — Pull Requests, In Depth

## 1. What this solves

A PR is where code goes from "done on my machine" to "reviewed and merged into what
everyone else builds on." A well-written PR gets reviewed fast and correctly; a bad one
(huge, undescribed, mixing three unrelated changes) sits for days and gets superficial
"LGTM" reviews that miss real problems. This is the single highest-leverage skill for
"knows the command" vs "knows how a team actually works."

## 2. Mental model

A PR is not a Git object — it's GitHub's layer on top, representing "please merge branch
A into branch B" plus a conversation (comments, review threads, CI status) attached to it.

```
feature/rate-limit  ────────►  PR #14  ────────►  main
(source branch)          (GitHub's tracked           (target branch)
                           comparison + comments
                           + CI status + reviews)
```

The PR updates automatically as you push more commits to the source branch — it's not a
snapshot taken once, it's a live view of "what would merging this branch do right now."

A **draft PR** is the same thing, marked explicitly not-ready — useful for "here's my
work in progress, don't review yet, but CI can run and I want visibility."

## 3. The commands / workflow

```bash
git push -u origin feature/rate-limit    # push your branch — enables the "Compare & pull request" button on GitHub
gh pr create                              # or create it from the terminal (Module 16 covers gh in full)
```

A PR description worth a reviewer's thanks, as a template:
```markdown
## What
One or two sentences: what does this change do.

## Why
The actual reasoning — what problem this solves, what happens without it.

## How to test
Concrete steps a reviewer can follow to verify it themselves.

## Screenshots (if UI)
Before/after, if relevant.
```

Keeping a PR small: a widely-held (if not universal) rule of thumb is that PRs are easier
to review well under roughly 300–400 changed lines — beyond that, reviewers start
skimming rather than reading, and real issues slip through.

## 4. Hands-on lab

**Step 1 — Open a real PR from your practice repo**

```bash
git switch main
git pull
git switch -c feature/add-contributing-guide
cat > CONTRIBUTING.md << 'EOF'
# Contributing

1. Branch from main.
2. Keep PRs small and focused.
3. Write a PR description that explains what and why.
EOF
git add CONTRIBUTING.md
git commit -m "docs: add CONTRIBUTING guide"
git push -u origin feature/add-contributing-guide
```
On GitHub, click the prompted "Compare & pull request" button.

**Step 2 — Write a real description**

Fill in the PR description using the template above, even though this is a small/solo
change — the practice of writing it is the point. Note the "What/Why/How to test"
structure directly in the PR body.

**Step 3 — Open it as a draft first**

Before clicking the final "Create pull request" button, note the dropdown arrow next to
it — select **"Create draft pull request"** instead. Expected: the PR shows a gray "Draft"
badge instead of the green "Open" one, and merging is disabled until you click "Ready for
review."

**Step 4 — Mark it ready**

Click **"Ready for review"** on the PR page. Expected: badge changes to green "Open,"
and (if branch protection requires it — Module 15) review requests can now be assigned.

**Step 5 — Request a reviewer**

If you have a second GitHub account or a friend/colleague to add, use the "Reviewers"
sidebar to request them. If working solo, note where this UI lives — you'll use it for
real the first time you have a teammate.

**Step 6 — Keep it small: split a PR that grew too big**

Simulate catching this before it becomes a problem:
```bash
git switch feature/add-contributing-guide
echo "unrelated: bump version number" > VERSION
git add VERSION
git commit -m "chore: bump version"
```
Notice this second commit is unrelated to the CONTRIBUTING.md change — a senior reviewer
would flag this as scope creep in one PR. Split it out:
```bash
git reset HEAD~1              # un-commit the VERSION bump, keep it unstaged
git stash
git switch main
git switch -c chore/bump-version
git stash pop
git add VERSION
git commit -m "chore: bump version"
git push -u origin chore/bump-version
```
Open this as its own separate PR — now each PR reviews one logical change.

## 5. Break it on purpose

Push a follow-up commit to an already-open PR, and observe how GitHub treats it —
this is the thing that surprises people the first time:

```bash
git switch feature/add-contributing-guide
echo "4. Run tests before pushing." >> CONTRIBUTING.md
git add CONTRIBUTING.md
git commit -m "docs: add testing step to CONTRIBUTING"
git push
```
Expected on GitHub: the existing PR #<n> updates automatically with the new commit — no
new PR is created. Any review comments/approvals from before this push may show as
"stale" (GitHub flags that the diff changed since a review), depending on branch
protection settings — this is exactly why reviewers sometimes ask you to hold off pushing
more changes until they've finished an in-progress review pass.

## 6. Check yourself

1. What actually happens on GitHub when you push a new commit to a branch that already
   has an open PR?
2. What's a draft PR for, and how is it different from a normal open PR?
3. Why does a smaller PR generally get better review quality, not just faster review?
4. What are the four sections in the PR description template above, and what's each one
   actually for?

<details>
<summary>Answers</summary>

1. The existing PR updates in place — the diff, commit list, and CI status all reflect
   the new commit; no new PR is created for it.
2. A draft PR is visible and can run CI, but signals "not ready for review yet" and
   disables merging until explicitly marked "Ready for review" — useful for early
   visibility on in-progress work.
3. Because reviewers read carefully up to a point and then start skimming as size grows —
   a smaller PR keeps the whole diff within what a person can actually hold in their head
   at once, so subtle bugs are more likely to be caught.
4. What (what the change does), Why (the reasoning/problem being solved), How to test
   (concrete verification steps for the reviewer), Screenshots (visual proof for UI
   changes) — each answers a different question a reviewer would otherwise have to ask in
   a comment.

</details>

## 7. What a senior would say in review

An empty or one-line PR description ("fixes bug") on anything non-trivial is a near-
automatic "can you add context?" comment before real review even starts — it costs the
reviewer time to reverse-engineer intent from a diff alone. The size discipline matters
more than people expect starting out: splitting a PR that's grown to include an unrelated
"while I was in there" change, even when it feels like extra overhead, is almost always
worth it for review quality and blame-ability later.

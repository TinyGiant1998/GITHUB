# Module 11 — GitHub Repo Setup, Issues, and Projects

## 1. What this solves

A repo without a README makes a new hire's first day harder. Without issue templates,
bug reports come in with missing information every time. Without CODEOWNERS, nobody
knows whose review actually matters on a given file. These are the "boring" GitHub
features that quietly determine whether a team's repo is pleasant or painful to work in.

## 2. Mental model

None of this is Git — it's GitHub's layer on top. These are files and settings that live
*in* your repo (README, LICENSE, CODEOWNERS, `.github/` templates) or in GitHub's own
database (Issues, Projects, labels, milestones) rather than in Git's object model. That
distinction matters: the file-based ones are versioned and reviewable like any code;
the database-based ones (issues, project boards) aren't part of your Git history at all.

```
Repo root
├── README.md              ← versioned, in Git history
├── LICENSE                 ← versioned, in Git history
├── CODEOWNERS               ← versioned, in Git history (in .github/ or root)
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    └── PULL_REQUEST_TEMPLATE.md

GitHub's database (NOT in git history)
├── Issues
├── Labels
├── Milestones
└── Projects (boards)
```

## 3. The commands / files

```bash
# CODEOWNERS syntax — placed at repo root or in .github/
# */payments/ @finance-team
# *.sql @database-team
# * @default-reviewer
```

```markdown
<!-- .github/ISSUE_TEMPLATE/bug_report.md -->
---
name: Bug report
about: Report something broken
labels: bug
---
**Describe the bug**

**Steps to reproduce**

**Expected behavior**

**Screenshots (if applicable)**
```

Linking a commit or PR to an issue to auto-close it: include one of these keywords in a
commit message or PR description, followed by the issue number:
```
Fixes #12
Closes #12
Resolves #12
```
When that commit/PR merges into the default branch, GitHub closes issue #12 automatically.

## 4. Hands-on lab

**Step 1 — Add a real README**

```bash
cd git-course-practice
cat > README.md << 'EOF'
# Git Course Practice

A repo built module-by-module while working through a Git & GitHub course.

## Structure
This repo accumulates history intentionally — branches, tags, and PRs
from every module are kept, not cleaned up, as a record of practice.
EOF
git add README.md
git commit -m "Write a real README"
git push
```

**Step 2 — Add a LICENSE**

On GitHub, use **Add file → Create new file**, type `LICENSE`, and GitHub offers a
license picker (MIT is a common default for practice/personal repos). Commit it directly
on `main` through the UI, then pull it down locally:
```bash
git pull
cat LICENSE | head -3
```

**Step 3 — Add issue templates**

```bash
mkdir -p .github/ISSUE_TEMPLATE
cat > .github/ISSUE_TEMPLATE/bug_report.md << 'EOF'
---
name: Bug report
about: Report something broken in the practice repo
labels: bug
---
**Describe the bug**

**Steps to reproduce**

**Expected behavior**
EOF
git add .github/ISSUE_TEMPLATE/bug_report.md
git commit -m "Add bug report issue template"
git push
```

**Step 4 — Open an issue using the template**

On GitHub → Issues → New issue. Confirm the template you just added appears as an option.
Create one titled "Practice issue for auto-close test" and note its number (e.g. `#1`).

**Step 5 — Add a CODEOWNERS file**

```bash
mkdir -p .github
cat > .github/CODEOWNERS << 'EOF'
# Default owner for everything in the repo
* @<your-github-username>
EOF
git add .github/CODEOWNERS
git commit -m "Add CODEOWNERS"
git push
```
On GitHub → Settings → check that CODEOWNERS is recognized (GitHub validates syntax and
flags errors on the file's page).

**Step 6 — Close an issue automatically via a commit**

```bash
git switch -c fix/practice-issue
echo "fix applied" > fix.txt
git add fix.txt
git commit -m "Apply fix for practice issue

Fixes #1"
git push -u origin fix/practice-issue
```
Open a PR from this branch (mechanics covered fully in Module 13) with "Fixes #1" in the
description, and merge it. Expected: issue #1 closes automatically the moment the merge
lands on `main`.

**Step 7 — Labels and a milestone**

On GitHub → Issues → Labels: note the defaults (`bug`, `enhancement`, `documentation`,
etc.) and create one custom label, e.g. `good-first-issue`. Then Issues → Milestones →
New milestone, name it `v1.0 practice milestone`, and assign an open issue to it.

**Step 8 — A Project board**

On GitHub → Projects → New project → pick the **Board** template. Add columns (Todo, In
Progress, Done) and drag an issue from Step 4/7 onto the board.

## 5. Break it on purpose

Write a CODEOWNERS rule that doesn't match what you expect, and debug it:

```bash
cat > .github/CODEOWNERS << 'EOF'
docs/ @<your-github-username>
EOF
git add .github/CODEOWNERS
git commit -m "Narrow CODEOWNERS to docs only"
git push
```
Now create a file *outside* `docs/` and open a PR touching it — on GitHub, check the PR's
"Reviewers" section: nobody gets auto-requested, because the rule only matches paths under
`docs/`, and this file isn't one. This is a common real mistake: a CODEOWNERS pattern
that's narrower than intended, silently leaving files unreviewed by anyone in particular.
Fix it:
```bash
cat > .github/CODEOWNERS << 'EOF'
* @<your-github-username>
docs/ @<your-github-username>
EOF
git add .github/CODEOWNERS
git commit -m "Add fallback CODEOWNERS rule for everything"
git push
```

## 6. Check yourself

1. Which of these live in Git history, and which live only in GitHub's database: README,
   Issues, CODEOWNERS, Project boards, Labels?
2. What keyword(s) in a commit message or PR description auto-close an issue on merge?
3. Why might a CODEOWNERS rule silently fail to request the reviewer you expected?
4. What's the practical difference between a label and a milestone?

<details>
<summary>Answers</summary>

1. In Git history: README, CODEOWNERS (both are real files, versioned like code).
   Only in GitHub's database: Issues, Project boards, Labels (none of these are files in
   your repo).
2. `Fixes`, `Closes`, or `Resolves`, followed by `#<issue-number>` — case-insensitive,
   works in commit messages or PR descriptions, triggers on merge to the default branch.
3. Because CODEOWNERS matches by path pattern, most-specific-match-wins — if your file
   doesn't fall under any listed path (and there's no catch-all `*` rule), no owner is
   assigned to it at all.
4. A label is a tag applied to any number of issues/PRs for categorization (bug, feature,
   priority) with no inherent deadline or grouping structure. A milestone groups issues/PRs
   toward a specific target (often a release), usually with a due date, and shows progress
   as a percentage complete.

</details>

## 7. What a senior would say in review

CODEOWNERS is easy to set up wrong in a way that's invisible until someone notices no one
got auto-requested on a sensitive file — always include a catch-all `*` rule, then get more
specific below it, not the other way around. Issue templates are a small thing that
compounds: a team with good templates gets actionable bug reports; a team without them
gets "it's broken" and a follow-up thread asking for repro steps every single time.

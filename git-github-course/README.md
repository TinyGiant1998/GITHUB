# Git & GitHub: Beginner to Day-One-Confident

A hands-on course built entirely around one practice repository you create and grow
module by module. By the end, that repo — its branches, commits, PRs, tags, and Actions
runs — is your proof of work.

**How this is organized:** each module lives in `modules/` as its own file. Work through
them in order; later modules assume the practice repo already has the history earlier
modules built. Don't skip the labs — reading a `git rebase` explanation and running one
are different skills, and the second one is the point of this course.

**Time budget:** roughly 1 hour/day. Modules are sized to run 1–3 sessions each. Some
(merge conflicts, rebase, PRs, Actions) are deliberately bigger — budget 2–3 sessions.

**Environment:** Windows 11, Git Bash and PowerShell both available. Commands are marked
`[Git Bash]` or `[PowerShell]` only where the syntax actually differs (paths, env vars,
quoting). Everything else runs identically in both.

---

## Folder structure to create

```
git-course-practice/          ← the repo you build throughout the course (on GitHub)
git-github-course/            ← this course material (not pushed anywhere, just notes)
├── README.md                 ← this file
├── CHEATSHEET.md
└── modules/
    ├── 00-setup.md
    ├── 01-repo-anatomy.md
    ├── 02-three-trees-basic-workflow.md
    ├── 03-gitignore-attributes-line-endings.md
    ├── 04-branching-detached-head.md
    ├── 05-merging-and-conflicts.md
    ├── 06-rebase.md
    ├── 07-undo-toolkit.md
    ├── 08-stash-tags-bisect-history-search.md
    ├── 09-remotes-fetch-pull-push.md
    ├── 10-forks-vs-branches.md
    ├── 11-github-repo-setup-issues-projects.md
    ├── 12-commit-messages-and-conventions.md
    ├── 13-pull-requests.md
    ├── 14-code-review.md
    ├── 15-merge-strategies-protected-branches.md
    ├── 16-gh-cli.md
    ├── 17-github-actions-ci.md
    ├── 18-team-workflows.md
    └── 19-advanced-topics.md
```

Keep the course notes (`git-github-course/`) separate from the practice repo
(`git-course-practice/`) — the former is your reference material, the latter is the
thing you're actually practicing in and pushing to GitHub.

---

## Progress checklist

### Foundations
- [ ] 00 — Setup: Git config, GitHub account, practice repo created
- [ ] 01 — Repo anatomy: blobs, trees, commits, refs, SHAs
- [ ] 02 — The three trees & the basic workflow
- [ ] 03 — .gitignore, .gitattributes, line-ending hell

### Branching and history
- [ ] 04 — Branching, switch vs checkout, detached HEAD
- [ ] 05 — Merging & conflicts (full module)
- [ ] 06 — Rebase, interactive rebase, the golden rule
- [ ] 07 — Undo toolkit: reset, revert, reflog, cherry-pick
- [ ] 08 — Stash, tags, bisect, blame, pickaxe

### Remotes and collaboration
- [ ] 09 — Remotes: fetch, pull, push, tracking branches
- [ ] 10 — Forks vs branches

### GitHub as a workplace tool
- [ ] 11 — Repo setup: README/LICENSE/CODEOWNERS, issues, labels, Projects
- [ ] 12 — Commit messages & Conventional Commits
- [ ] 13 — Pull requests, in depth
- [ ] 14 — Code review, from both sides
- [ ] 15 — Merge strategies & protected branches
- [ ] 16 — gh CLI workflow

### CI and automation
- [ ] 17 — GitHub Actions from zero

### Team workflows
- [ ] 18 — Git Flow vs GitHub Flow vs trunk-based, hotfixes, releases

### Advanced
- [ ] 19 — Submodules, LFS, worktrees, sparse checkout, signing

---

## Ground rules for the practice repo

1. Create it on GitHub first (empty, no README) — you'll initialize it locally in Module 00.
2. Never delete it once you start — later modules build on earlier history on purpose,
   including the mess you'll make in "break it on purpose" sections.
3. Where a module needs a second "teammate" (for conflicts, PR review, force-push
   recovery), you'll simulate it with a second local clone. This is called out explicitly
   each time it's needed.

Start with `modules/00-setup.md`.

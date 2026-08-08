# Module 16 — The gh CLI

## 1. What this solves

Switching to a browser for every issue, PR, or review breaks flow when you're already in
a terminal. `gh` brings GitHub's core workflows — repo creation, PR creation/review/merge,
issue management, checking CI runs — into the command line, so you rarely need to
context-switch for routine actions.

## 2. Mental model

`gh` is a thin, authenticated wrapper around GitHub's API and web actions. It doesn't
replace `git` — you still use `git` for commits, branches, and pushes. `gh` handles
everything that's GitHub-specific (PRs, issues, Actions runs) that plain Git has no
concept of.

```
git   → talks to any Git remote, knows nothing about "pull requests" as a concept
gh    → talks specifically to GitHub's API, knows about PRs, issues, Actions, releases
```

## 3. The commands

```bash
gh auth login                       # one-time authentication setup
gh repo create <name> --public       # create a new GitHub repo from the terminal
gh repo clone <owner>/<repo>           # clone (equivalent to git clone but resolves the URL for you)
gh repo view --web                       # open the current repo on github.com

gh pr create                              # open a PR from your current branch, interactively prompts for title/body
gh pr create --fill                        # auto-fill title/body from the last commit
gh pr list                                   # list open PRs
gh pr checkout <number>                       # fetch and switch to a PR's branch locally
gh pr view <number>                             # see a PR's details in the terminal
gh pr view <number> --web                        # open it in the browser instead
gh pr review <number> --approve                   # approve from the terminal
gh pr review <number> --request-changes --body "..."  # request changes with a comment
gh pr merge <number> --squash                       # merge using a specific strategy
gh pr status                                          # PRs relevant to you: yours, requesting your review, etc.

gh issue create --title "..." --body "..."             # create an issue
gh issue list                                            # list issues
gh issue close <number>                                   # close one

gh run list                                                 # recent Actions workflow runs
gh run view <run-id>                                          # details of a specific run
gh run watch                                                    # live-follow the current run
```

## 4. Hands-on lab

**Step 1 — Install and authenticate**

```bash
# [Git Bash or PowerShell]
gh --version
gh auth login
```
Follow the prompts: choose GitHub.com, HTTPS, and authenticate via browser (recommended)
or a personal access token.

**Step 2 — Confirm auth and view your repo**

```bash
cd git-course-practice
gh repo view
```
Expected: repo name, description, and URL printed in the terminal.

**Step 3 — Create a PR entirely from the terminal**

```bash
git switch main
git pull
git switch -c feature/gh-cli-practice
echo "Practiced the gh CLI workflow." >> README.md
git add README.md
git commit -m "docs: note gh CLI practice"
git push -u origin feature/gh-cli-practice
gh pr create --fill
```
Expected: a PR is created, and `gh` prints its URL — no browser required.

**Step 4 — List and inspect PRs**

```bash
gh pr list
gh pr view --web   # opens the one for your current branch in the browser to confirm it matches
```

**Step 5 — Review from the terminal**

If you have a second account/collaborator, have them run:
```bash
gh pr checkout <number>
# inspect the code locally
gh pr review <number> --approve --body "Looks good, thanks!"
```
If working solo, note the command exists and dry-run reading its `--help`:
```bash
gh pr review --help
```

**Step 6 — Merge from the terminal**

```bash
gh pr merge feature/gh-cli-practice --squash --delete-branch
```
Expected: merges the PR using squash strategy and deletes the remote branch afterward in
one command — three separate browser clicks replaced by one terminal command.

**Step 7 — Check CI runs (forward reference to Module 17)**

```bash
gh run list
```
Expected: empty or minimal output until Module 17 sets up an actual workflow — revisit
this command after that module to see it populated.

## 5. Break it on purpose

Try a `gh` command while unauthenticated (simulate by logging out), and read the recovery
path:

```bash
gh auth logout
gh pr list
```
Expected:
```
To get started with GitHub CLI, please run:  gh auth login
```
This is intentionally unambiguous — recover:
```bash
gh auth login
gh auth status
```
Expected: confirms you're logged in again, with the account name and token scopes shown.

## 6. Check yourself

1. What does `gh` do that plain `git` fundamentally cannot?
2. What's the difference between `gh pr view <number>` and `gh pr view <number> --web`?
3. What does `gh pr checkout <number>` do, mechanically, in terms of git operations?
4. Why might a team standardize on `gh pr merge --squash` in CI/scripts rather than
   clicking the button on GitHub each time?

<details>
<summary>Answers</summary>

1. `gh` talks to GitHub's API for GitHub-specific concepts — pull requests, issues,
   Actions runs, releases — none of which exist in Git's own data model; plain `git` has
   no awareness of any of them.
2. `--web` opens the PR in your default browser; without it, `gh` prints the PR's details
   (title, description, status, comments) directly in the terminal.
3. It fetches the PR's source branch and creates/switches to a local branch tracking it —
   equivalent to manually adding the contributor's fork as a remote and checking out their
   branch, done in one step.
4. Consistency and automatability — a scripted `gh pr merge --squash` behaves identically
   every time and can be run from CI/automation, whereas clicking a button relies on a
   human remembering which strategy to pick each time.

</details>

## 7. What a senior would say in review

`gh` isn't required — plenty of experienced engineers live entirely in the GitHub web UI
and are perfectly effective. It's a genuine productivity multiplier once your workflow
involves frequent PR/issue interaction from the terminal, especially paired with shell
scripting (`gh pr list --json ... | jq ...` for custom dashboards). Worth learning early,
not because it's required, but because it removes friction from the parts of the job
you'll do most often.

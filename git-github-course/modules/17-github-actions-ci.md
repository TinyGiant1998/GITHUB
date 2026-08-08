# Module 17 — GitHub Actions: CI From Zero

## 1. What this solves

Without CI, "it works on my machine" is the only test a PR gets before merging — bugs,
broken builds, and lint violations reach `main` (and often production) that a two-minute
automated check would have caught. GitHub Actions runs your tests/linting/build on every
PR automatically, and paired with required status checks (Module 15), makes it physically
impossible to merge broken code without an explicit override.

## 2. Mental model

A **workflow** is a YAML file in `.github/workflows/` describing when to run (triggers)
and what to do (jobs → steps). GitHub spins up a fresh virtual machine (a **runner**) for
each job, runs your steps on it, and reports pass/fail back to the PR.

```
.github/workflows/ci.yml
  trigger: on pull_request
       │
       ▼
  Job: "test"  (runs on a fresh ubuntu-latest VM)
    Step 1: checkout code
    Step 2: install dependencies
    Step 3: run linter
    Step 4: run tests
       │
       ▼
  Result reported back to the PR as a status check
  (✓ green check, or ✗ red X, visible right on the PR page)
```

Each job gets its own fresh runner — steps within a job share filesystem state, but
separate jobs don't (unless you explicitly pass data between them via artifacts).

## 3. The commands / file anatomy

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm install
      - run: npm run lint
      - run: npm test
```

Key vocabulary:
```
on:          the trigger — pull_request, push, workflow_dispatch (manual), schedule, etc.
jobs:        one or more independent units of work, each on its own runner
runs-on:     which VM image (ubuntu-latest, windows-latest, macos-latest)
steps:       sequential actions within a job — "uses" runs a prebuilt Action, "run" runs a shell command
secrets:     encrypted values (API keys, tokens) available to workflows via ${{ secrets.NAME }}
environments: named deployment targets with their own secrets/protection rules (e.g. "production")
```

## 4. Hands-on lab

**Step 1 — Write a minimal workflow**

```bash
git switch main
git pull
git switch -c ci/add-basic-workflow
mkdir -p .github/workflows
cat > .github/workflows/ci.yml << 'EOF'
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run a basic check
        run: |
          echo "Running checks..."
          test -f README.md && echo "README exists, check passed"
EOF
git add .github/workflows/ci.yml
git commit -m "ci: add basic workflow"
git push -u origin ci/add-basic-workflow
```

**Step 2 — Open a PR and watch it run**

Open a PR from `ci/add-basic-workflow`. On GitHub, the PR page shows a yellow dot (running)
then a green check (passed) or red X (failed) near the bottom, under "Some checks haven't
completed yet" / "All checks have passed."

Click **Details** next to the check to see the full log output.

**Step 3 — Read a failing run and fix it**

Deliberately break the check:
```bash
git switch ci/add-basic-workflow
mv README.md README_renamed.md
git add -A
git commit -m "Accidentally rename README"
git push
```
Expected on the PR: red X. Click into the run's logs:
```
Run test -f README.md && echo "README exists, check passed"
##[error]Process completed with exit code 1.
```
Fix it:
```bash
mv README_renamed.md README.md
git add -A
git commit -m "Restore README filename"
git push
```
Expected: the check re-runs automatically on the new push, turns green.

**Step 4 — A more realistic workflow: lint + test**

Assuming a simple project structure (adapt to whatever language fits your practice repo
— this example uses a minimal Node setup since it's widely runnable):
```bash
cat > package.json << 'EOF'
{
  "name": "git-course-practice",
  "version": "1.0.0",
  "scripts": {
    "lint": "echo 'Linting...' && exit 0",
    "test": "echo 'Running tests...' && exit 0"
  }
}
EOF
cat > .github/workflows/ci.yml << 'EOF'
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm install
      - run: npm run lint
      - run: npm test
EOF
git add package.json .github/workflows/ci.yml
git commit -m "ci: add lint and test steps"
git push
```
Expected: the PR's check now runs `npm install`, `npm run lint`, `npm test` in sequence,
visible step-by-step in the log.

**Step 5 — Make CI a required status check**

Back in Settings → Branches → your `main` protection rule → "Require status checks to pass
before merging" → search for and add the `test` job by name. Now merging is blocked until
this specific check passes — the concrete mechanism referenced in Module 15.

**Step 6 — Secrets and a simple deploy job**

```bash
# On GitHub: Settings → Secrets and variables → Actions → New repository secret
# Name: EXAMPLE_TOKEN   Value: (any placeholder string for practice)
```
```yaml
# add to .github/workflows/ci.yml, as a second job
  deploy:
    runs-on: ubuntu-latest
    needs: test
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Simulated deploy
        run: echo "Deploying with token starting: ${EXAMPLE_TOKEN:0:4}..."
        env:
          EXAMPLE_TOKEN: ${{ secrets.EXAMPLE_TOKEN }}
```
`needs: test` makes this job wait for `test` to succeed first. `if: github.ref ==
'refs/heads/main'` ensures it only runs on pushes to `main`, not every PR — a real deploy
job shouldn't fire on every branch.

## 5. Break it on purpose

Introduce a real lint failure and trace it end-to-end:

```bash
cat > package.json << 'EOF'
{
  "name": "git-course-practice",
  "version": "1.0.0",
  "scripts": {
    "lint": "echo 'Lint error: unused variable found' && exit 1",
    "test": "echo 'Running tests...' && exit 0"
  }
}
EOF
git add package.json
git commit -m "Simulate a lint failure"
git push
```
Expected: PR shows red X, merge button is grayed out (given Step 5's required check
setup) with a message like "Merging is blocked — required status check 'test' has
failed." Fix and confirm recovery:
```bash
cat > package.json << 'EOF'
{
  "name": "git-course-practice",
  "version": "1.0.0",
  "scripts": {
    "lint": "echo 'Linting...' && exit 0",
    "test": "echo 'Running tests...' && exit 0"
  }
}
EOF
git add package.json
git commit -m "Fix simulated lint failure"
git push
```
Expected: check turns green, merge button becomes available again.

## 6. Check yourself

1. What triggers a workflow run, and where is that configured?
2. What's the difference between a job and a step?
3. Why does each job get a completely fresh runner, and what does that mean for sharing
   state between two jobs?
4. What does `needs: test` do in a job definition?
5. Why should a deploy job typically be restricted with an `if:` condition on the branch?

<details>
<summary>Answers</summary>

1. The `on:` block in the workflow YAML — e.g. `pull_request`, `push`, a schedule, or
   manual dispatch. GitHub watches for that event and starts the workflow automatically.
2. A job is an independent unit that runs on its own fresh VM; a step is one command or
   action *within* a job, running sequentially and sharing that job's filesystem state
   with other steps in the same job.
3. Isolation and reproducibility — each run starts from a clean, known state, with no
   leftover state from unrelated jobs. Sharing data between jobs requires explicit
   mechanisms (artifacts, outputs) rather than just relying on shared disk.
4. It makes this job wait for the named job (`test`) to complete successfully before
   starting — creating an explicit dependency/ordering between jobs that would otherwise
   run in parallel.
5. Because without it, the deploy job would trigger on every PR from every branch, not
   just merges to `main` — risking deploying unreviewed, unmerged code.

</details>

## 7. What a senior would say in review

A red CI check on a PR is treated as a hard blocker on virtually every team — pushing
back with "it's just a flaky test" without actually verifying that is a fast way to lose
credibility; if a test genuinely is flaky, that's a bug in the test suite worth its own
ticket, not something to wave away per-PR. Secrets management is worth taking seriously
from day one: never echo a full secret value in logs (note the `:0:4` truncation trick
above — even placeholder examples should model that habit), and never hardcode a real
token in a workflow file instead of using `secrets.*`.

## 8. Bonus: Dependabot, pre-commit hooks, and Husky

Three related-but-distinct automation tools worth recognizing, even briefly:

**Dependabot** — GitHub-native, no install required. Add `.github/dependabot.yml`:
```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
```
This makes Dependabot open PRs automatically when a dependency has a newer version
(or, separately, a security patch) — you review and merge like any other PR.

**Pre-commit hooks** — scripts that run locally, before a commit is even created, to
catch problems before they reach CI at all. Git looks for an executable script at
`.git/hooks/pre-commit`:
```bash
#!/bin/sh
npm run lint || exit 1
```
Native Git hooks live in `.git/hooks/` and are **not** version-controlled by default
(that folder isn't tracked) — which is exactly the problem **Husky** solves.

**Husky** — a small package that manages Git hooks *as versioned project files*, so every
contributor gets the same hooks automatically on `npm install`, rather than relying on
each person to manually copy a script into their own untracked `.git/hooks/` folder.

```bash
npm install husky --save-dev
npx husky init
echo "npm run lint" > .husky/pre-commit
git add .husky package.json
git commit -m "chore: add husky pre-commit lint hook"
```
Now `.husky/pre-commit` is a real, committed file — every clone of the repo gets the same
enforced local check automatically.

**Where each one fits:** Dependabot = staying current on dependencies without manual
tracking. Pre-commit hooks (raw or via Husky) = catching problems locally, before a commit
even happens, faster feedback than waiting for CI. GitHub Actions CI = the non-negotiable
backstop that runs regardless of whether someone's local hooks are set up correctly —
never rely on local hooks alone for anything that actually must be enforced.

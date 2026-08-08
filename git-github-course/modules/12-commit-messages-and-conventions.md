# Module 12 — Commit Messages & Conventional Commits

## 1. What this solves

`git log` is one of the most-read pieces of documentation in any codebase, and it's
entirely written by developers under deadline pressure, which is exactly why it's so
often bad. A good commit message is how the next person (often you, in six months)
understands *why* a change happened — the diff already shows *what* changed; the message
is the only place "why" gets recorded.

## 2. Mental model

The subject line and body serve different readers at different moments:

```
feat(auth): add password reset flow          ← subject: scannable in `git log --oneline`,
                                                 in a PR list, in a release changelog

Users previously had no way to recover        ← body: read by someone who's already
access if they forgot their password,          decided the subject line is relevant
requiring a manual support ticket. This        and wants the actual reasoning
adds a self-service flow via email token.

Closes #142
```

Rule of thumb worth internalizing: **the subject explains what changed; the body explains
why** — never restate the diff in prose, that's what `git show` is for.

**Conventional Commits** is a structured subject-line format some teams adopt:
```
<type>(<optional scope>): <description>

feat:     a new feature
fix:      a bug fix
chore:    tooling/build changes, no production code change
docs:     documentation only
refactor: code change that neither fixes a bug nor adds a feature
test:     adding or correcting tests
```
Its main payoff: tooling (like `semantic-release`) can auto-generate changelogs and
version bumps directly from commit history, because the type is machine-parseable.

## 3. The commands / conventions

```bash
git commit -m "Subject line"                    # subject only
git commit -m "Subject line" -m "Body paragraph"  # subject + body, two -m flags
git commit                                          # opens $EDITOR for a multi-line message properly
git log --oneline                                    # subjects only — good messages make this genuinely useful
```

Subject line rules that are close to universal (not just convention):
- Keep it to ~50 characters where possible; GitHub truncates longer ones in list views.
- Use the imperative mood: "Add feature" not "Added feature" or "Adds feature" — this
  matches Git's own generated messages (e.g. "Merge branch...") and reads correctly in
  `git log`.
- No trailing period.
- Capitalize the first word.

Branch naming (team convention, not a Git rule):
```
feature/short-description
fix/short-description
chore/short-description
<ticket-id>-short-description       # e.g. PROJ-123-password-reset
```

## 4. Hands-on lab

**Step 1 — Write a bad commit, then a good one, side by side**

```bash
git switch main
echo "reset token generation" > reset_token.rb
git add reset_token.rb
git commit -m "stuff"
```
```bash
echo "reset token expiry logic" >> reset_token.rb
git add reset_token.rb
git commit -m "fixed the thing where it broke"
```
Look at these in context:
```bash
git log --oneline -2
```
Expected: two genuinely useless lines in what should be a useful log.

**Step 2 — Rewrite them properly (using rebase, from Module 06)**

```bash
git rebase -i HEAD~2
```
Mark both as `reword`, and replace with:
```
Add password reset token generation
Fix token expiry check to use UTC consistently
```
```bash
git log --oneline -2
```
Expected: two subjects that would actually mean something to a teammate scanning history.

**Step 3 — Practice a subject + body commit**

```bash
echo "email delivery integration" > mailer.rb
git add mailer.rb
git commit -m "Add password reset email delivery" -m "Uses the existing SMTP config rather than a new service, since volume is low enough not to justify a dedicated provider yet."
git log -1
```
Expected: `git log` (without `--oneline`) shows both the subject and the body as separate
paragraphs.

**Step 4 — Practice Conventional Commits format**

```bash
echo "rate limiting" > rate_limit.rb
git add rate_limit.rb
git commit -m "feat(auth): add rate limiting to reset endpoint"
echo "typo fix" >> README.md
git add README.md
git commit -m "docs: fix typo in setup instructions"
git log --oneline -2
```

**Step 5 — Practice branch naming**

```bash
git switch -c feature/rate-limit-reset-endpoint
```

## 5. Break it on purpose

Write a commit message that describes the diff instead of the reasoning, then fix it —
the mistake is subtler than "stuff" and worth catching in yourself:

```bash
echo "MAX_ATTEMPTS = 5" > config.rb
git add config.rb
git commit -m "Change MAX_ATTEMPTS from 3 to 5"
```
This *looks* fine — it's specific, not vague like "stuff." But it only restates what the
diff already shows. Rewrite it to explain the actual reasoning:
```bash
git rebase -i HEAD~1
```
Reword to:
```
Raise reset attempt limit to reduce false lockouts

Support tickets showed legitimate users hitting the 3-attempt cap from
typos alone. Raised to 5 based on observed retry patterns.
```
This is the real skill this module is building: not "is the message technically
non-empty," but "does it answer a question `git diff` can't."

## 6. Check yourself

1. What's the difference in purpose between a commit's subject line and its body?
2. Why does "Add feature" (imperative) read better in `git log` than "Added feature"?
3. What's the actual payoff of Conventional Commits' `type:` prefix, beyond readability?
4. What's wrong with a commit message that just restates the diff in prose?

<details>
<summary>Answers</summary>

1. The subject is for scanning — `git log --oneline`, PR lists, changelogs. The body is
   for someone who's already decided the commit is relevant and wants the reasoning behind
   it, which the diff alone can't show.
2. Because Git's own auto-generated messages ("Merge branch 'x'", "Revert 'y'") use the
   imperative mood — matching it means your manually-written history reads consistently
   alongside Git's own entries.
3. It's machine-parseable — tools like `semantic-release` can auto-generate changelogs and
   determine version bumps (feat = minor, fix = patch, breaking change = major) directly
   from commit history without a human curating a changelog by hand.
4. The diff already shows *what* changed — a message restating that adds no information a
   reader couldn't get from `git show`. The message's job is to explain *why*, which is
   invisible in the diff alone.

</details>

## 7. What a senior would say in review

A PR full of "fix," "fix again," "actually fix" commits isn't usually blocked on that
alone — but a senior will often ask you to squash them (Module 06) before merge, because
that history provides zero value to anyone reading it later. Conventional Commits is
genuinely a team choice, not a Git rule — some teams enforce it with a commit-msg hook
(Module 17/19), plenty of good teams don't use it at all. What's universal: explain *why*,
not *what* — that one habit matters regardless of format.

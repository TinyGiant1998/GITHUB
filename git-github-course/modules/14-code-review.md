# Module 14 — Code Review, From Both Sides

## 1. What this solves

Code review is where bugs get caught before production, knowledge spreads across a team,
and (less discussed but real) where new hires build trust and reputation. Reviewing badly
— rubber-stamping, or conversely nitpicking style on every line — damages a team either
way. Receiving review badly (defensive, ego-driven) makes people reluctant to review your
work honestly next time. Both sides are skills, and this module practices both.

## 2. Mental model

A review pass produces one of three verdicts:

```
Comment          → feedback without blocking ("have you considered X?")
Approve           → looks good, can be merged (possibly with minor optional comments)
Request changes    → blocking — author must address before merge is allowed
                      (if branch protection requires review, this literally blocks the merge button)
```

Review comments attach to specific lines and can include a **suggested change** — a
one-click-acceptable diff the reviewer proposes inline, which the author can apply
directly without manually retyping it.

```
PR diff line:  const x = fetchData()

Reviewer suggests:
  const x = await fetchData()

Author clicks "Commit suggestion" → a new commit is added to the PR with exactly that change
```

Receiving review well is a specific, learnable behavior: read every comment fully before
responding, push fixup commits (not force-pushed rewrites mid-review — that erases the
diff the reviewer was looking at), resolve each thread once addressed, and explicitly
re-request review when ready for another pass.

## 3. The commands / workflow

```bash
git commit --fixup=<sha>          # create a fixup commit tied to an earlier commit (for later autosquash)
git rebase -i --autosquash <base>  # automatically reorders fixups next to their target commits
git push                             # push fixups as new commits DURING review (don't force-push mid-review)
git rebase -i <base>                   # squash everything cleanly AFTER review approves, right before merge
```

On GitHub, as a reviewer: **Files changed** tab → click the `+` next to a line to comment
→ optionally click the suggestion icon to propose an exact replacement. As an author:
each thread has a **Resolve conversation** button — use it once you've actually addressed
the comment (via a new commit or a reply explaining why not), not preemptively.

## 4. Hands-on lab

Since realistic review needs two participants, this lab uses a second local
clone/simulated account to represent "the reviewer" — or, if you have a real second
GitHub account or colleague, use that instead for full realism.

**Step 1 — Open a PR with an intentional issue to review**

```bash
git switch main
git pull
git switch -c feature/rate-limit-config
cat > rate_limit_config.rb << 'EOF'
MAX_ATTEMPTS = 5
WINDOW_SECONDS = 60

def rate_limited?(attempts)
  attempts > MAX_ATTEMPTS
end
EOF
git add rate_limit_config.rb
git commit -m "feat: add rate limit configuration"
git push -u origin feature/rate-limit-config
```
Open the PR on GitHub with a description.

**Step 2 — Review it yourself, deliberately, as if you were someone else**

On the **Files changed** tab, add a line comment on `attempts > MAX_ATTEMPTS`:
> "Should this be `>=`? If MAX_ATTEMPTS is 5, a 6th attempt is blocked here, but is 5
> itself supposed to be the last *allowed* attempt or the first *blocked* one? Worth a
> comment either way."

Use the suggestion feature: select that line, click the suggestion icon, and propose:
```ruby
attempts >= MAX_ATTEMPTS
```

**Step 3 — Submit the review**

Click **Review changes** → select **Request changes** (since the off-by-one is a real
blocking concern) → submit.

**Step 4 — Respond as the author**

Accept the suggestion directly on GitHub ("Commit suggestion"), or do it locally:
```bash
git pull    # if you accepted via GitHub's UI, pull the new commit it created
```
Reply to the thread: "Good catch — updated to `>=` so MAX_ATTEMPTS is the last allowed
attempt." Click **Resolve conversation**.

**Step 5 — Re-request review**

On the PR page, click the refresh icon next to the reviewer's name under "Reviewers" to
re-request their review — this is the explicit signal "I've addressed your feedback,
please look again," rather than assuming they'll notice on their own.

**Step 6 — Practice pushing fixups instead of rewriting history mid-review**

```bash
echo "# TODO: consider a sliding window instead of fixed window" >> rate_limit_config.rb
git add rate_limit_config.rb
git commit -m "Address review: note sliding window consideration"
git push
```
Note: this adds a new commit on top rather than amending/rebasing — during an active
review, the reviewer's mental model of "what have I already looked at" depends on new
changes being new commits, not a rewritten history that invalidates their prior read.

## 5. Break it on purpose

Force-push a rewritten history mid-review, and see why reviewers dislike it:

```bash
git rebase -i HEAD~2    # squash the two most recent commits together
git push --force-with-lease
```
Expected on GitHub: the "Files changed" tab may show a note that the branch was
force-pushed; any outstanding review comments tied to now-nonexistent commit SHAs can
become harder to trace back to their original context, and reviewers who had the old diff
open may find it no longer matches. This is exactly why the etiquette is: push additional
fixup commits *during* review, and only clean up history (squash/rebase) *after* approval,
right before merge — not in between rounds of active feedback.

## 6. Check yourself

1. What's the practical difference between "Comment," "Approve," and "Request changes"?
2. Why should you generally avoid force-pushing a rewritten history in the middle of an
   active review?
3. What does clicking a suggested change actually do, mechanically?
4. What's the etiquette difference between resolving a thread yourself vs waiting for the
   reviewer to resolve it?

<details>
<summary>Answers</summary>

1. "Comment" is non-blocking feedback. "Approve" signals the PR can be merged (with or
   without minor optional notes). "Request changes" is blocking — if branch protection
   requires review, it literally disables the merge button until addressed and
   re-approved (or dismissed).
2. Because it invalidates the specific commits the reviewer already read and commented
   on — new commits let the reviewer diff "what changed since I last looked," while a
   rewritten history forces them to re-review the whole thing from scratch.
3. It creates a new commit on the PR's branch applying exactly the diff the reviewer
   proposed — the author doesn't need to manually retype or locally apply anything.
4. Generally, the *author* resolves a thread once they've made the change addressing it
   (or explained why not) — resolving your own unaddressed comments, or resolving a
   reviewer's comment without actually responding to it, reads as dismissive.

</details>

## 7. What a senior would say in review

The judgment call that separates good reviewers from thorough-but-unhelpful ones: comment
on things that matter (correctness, security, maintainability) and let genuinely minor
style preferences go, or mark them explicitly as "nit:" so the author knows it's optional.
On receiving review: getting a "Request changes" isn't a personal judgment — treat it as
free information about your blind spots, address it directly, and re-request review
promptly rather than letting a PR go quiet after feedback lands.

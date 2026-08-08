# Module 03 — .gitignore, .gitattributes, and Windows Line-Ending Hell

## 1. What this solves

Without `.gitignore`, every `node_modules/`, build artifact, and IDE config file becomes
a candidate for an accidental commit — bloating the repo and creating diffs nobody can
review. Without handling line endings correctly on Windows, you get "every line of this
file changed" diffs on a PR where you touched one line, because Git silently converted
`\n` to `\r\n` (or vice versa) for the whole file. This is one of the most common
Windows-developer-on-a-cross-platform-team problems, and it's entirely preventable.

## 2. Mental model

`.gitignore` doesn't affect files Git is *already tracking* — only untracked ones. This
trips people up constantly: adding a pattern to `.gitignore` for a file you already
committed does nothing until you explicitly untrack it.

Line endings: Unix/Mac use `\n` (LF). Windows uses `\r\n` (CRLF). Git can silently convert
between them on checkout/commit based on `core.autocrlf`. The danger: if your setting
doesn't match your team's, every file you touch gets its *entire* line-ending set
converted, and that shows up as a wall of changed lines in your diff even though you only
edited one line.

```
Repo storage (should be):  LF only, always     ← the portable source of truth
Your working directory:    CRLF (if autocrlf=true) or LF (if autocrlf=input)
```

`.gitattributes` is the fix that doesn't depend on every developer's local config being
correct — it's committed to the repo, so it applies uniformly for everyone who clones it.

## 3. The commands

```bash
git rm --cached <file>          # stop tracking a file WITHOUT deleting it locally
git rm -r --cached <dir>        # same, for a whole directory (e.g. after adding it to .gitignore too late)
git check-ignore -v <file>      # debug: why is/isn't this file ignored?
git config --global core.autocrlf true    # Windows recommendation: convert to CRLF on checkout, LF on commit
git config --global core.autocrlf input   # alternative: never convert on checkout, only normalize to LF on commit
```

`.gitignore` patterns worth knowing:
```gitignore
node_modules/       # trailing slash = directory only
*.log               # wildcard by extension
.env                 # exact filename, anywhere it appears... almost
.env.*
!.env.example        # negation: un-ignore a specific file that would otherwise match above
/build               # leading slash = only at repo root, not nested folders named "build"
```

`.gitattributes` — the actually-portable line-ending fix:
```gitattributes
* text=auto              # normalize everything Git considers text, LF in the repo, native on checkout
*.sh text eol=lf          # force LF always, even on Windows checkout (shell scripts break with CRLF)
*.bat text eol=crlf        # force CRLF always (Windows batch files expect it)
*.png binary               # explicitly binary — never touch line endings, never diff as text
```

## 4. Hands-on lab

**Step 1 — The "added too late" gitignore problem**

```bash
mkdir build
echo "compiled output" > build/output.txt
git add build/
git commit -m "Oops, committed build output"
```

Now add it to `.gitignore` and watch that this alone does nothing:

```bash
echo "/build" >> .gitignore
git status
```
Expected: `build/output.txt` **does not** disappear from tracking — `.gitignore` only
stops *new* untracked files from being added, it doesn't retroactively untrack.

**Step 2 — Actually fix it**

```bash
git rm -r --cached build/
git add .gitignore
git commit -m "Untrack build directory and ignore it going forward"
git status
```
Expected: clean status; `build/output.txt` still exists on disk (check with `ls build/`)
but Git no longer tracks it.

**Step 3 — Confirm .gitignore is working now**

```bash
echo "more output" > build/another.txt
git status
```
Expected: clean — `build/` doesn't show up as untracked anymore.

**Step 4 — Debug an ignore pattern**

```bash
git check-ignore -v build/another.txt
```
Expected: shows exactly which line of which file caused the ignore — useful when a
pattern isn't matching what you expect.

**Step 5 — Set up .gitattributes for line endings**

```bash
cat > .gitattributes << 'EOF'
* text=auto
*.sh text eol=lf
EOF
git add .gitattributes
git commit -m "Add .gitattributes for consistent line endings"
```

**Step 6 — Check your current autocrlf setting**

```bash
git config --get core.autocrlf
```
If unset or `false` on Windows, set the recommended value:
```bash
git config --global core.autocrlf true
```

## 5. Break it on purpose

Create the classic "entire file changed" diff by mismatching line endings:

```bash
git config core.autocrlf false     # locally override, simulating a misconfigured setup
printf "line one\r\nline two\r\n" > crlf-test.txt
git add crlf-test.txt
git commit -m "Add file with CRLF line endings"
```

Now fix the mismatch and observe the noisy diff it causes:

```bash
git config core.autocrlf true
echo "" >> crlf-test.txt   # trivial edit — add a blank line
git diff
```
Expected: the diff shows far more changed lines than the one you made — because the
`.gitattributes` normalization (or autocrlf, whichever is active) rewrites every line
ending in the file the moment Git touches it again. This is the exact "why does my
one-line PR show 40 changed lines" scenario. Recovery/prevention: commit `.gitattributes`
*before* anyone starts editing files, so the normalization happens once, cleanly, up
front — not scattered across unrelated PRs later.

Clean up:
```bash
git rm crlf-test.txt
git commit -m "Remove CRLF test file"
git config --unset core.autocrlf   # restore the global setting from step 5 above
```

## 6. Check yourself

1. Why doesn't adding a pattern to `.gitignore` remove an already-tracked file from Git?
2. What's the difference between `core.autocrlf true` and `core.autocrlf input`?
3. Why is `.gitattributes` more reliable than everyone setting `core.autocrlf` correctly
   themselves?
4. What does the leading `/` mean in a `.gitignore` pattern like `/build`?

<details>
<summary>Answers</summary>

1. `.gitignore` only governs what Git considers when scanning for *untracked* files —
   once a file is tracked, Git watches it for changes regardless of ignore patterns.
2. `true` converts LF→CRLF on checkout and CRLF→LF on commit (typical Windows default).
   `input` never converts on checkout, only normalizes CRLF→LF on commit (common on
   Mac/Linux, and sometimes recommended on Windows too, to avoid ever writing CRLF locally).
3. Because it's committed to the repo itself — it applies the same rule to every clone,
   regardless of each individual developer's global Git config, removing an entire class
   of "works on my machine" line-ending bugs.
4. It anchors the pattern to the repo root only — without it, `build` would match any
   directory named `build` at any depth in the tree.

</details>

## 7. What a senior would say in review

If a PR review is 80% whitespace/line-ending noise around a 5-line actual change, that's
an immediate "please fix your line endings and re-push" — it makes the real diff
unreviewable. Also: a senior will flag `.env` files or credentials committed even once,
even if later removed and gitignored — because the secret is still sitting in Git history
(Module 07/CHEATSHEET "Oh no" section covers actually purging it, which is a bigger job
than just deleting the file).

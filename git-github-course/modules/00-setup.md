# Module 00 — Setup

## 1. What this solves

Before any of this makes sense, Git needs to know who you are (every commit is signed
with a name/email), and you need somewhere real to push to. Skipping proper config is
why you'll see commits from `you <you@yourlaptop.localdomain>` in a company repo — a
small embarrassment that's free to avoid now.

## 2. Mental model

Git config is layered: **system** (all users on the machine) → **global** (all repos for
you) → **local** (this repo only). Local always wins. This is why you'll sometimes see a
work laptop with a global personal email but a local override per-repo pointing at a work
email — a real thing teams do.

## 3. The commands

```bash
# [Git Bash or PowerShell — identical]
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"   # if you use VS Code; see note below
git config --list --show-origin                 # see every setting and where it came from
```

Useful aliases (optional, but everyone eventually writes these):

```bash
git config --global alias.st "status -sb"
git config --global alias.co switch
git config --global alias.lg "log --oneline --graph --decorate --all"
```

Credential handling on Windows: install **Git Credential Manager** (bundled with Git for
Windows by default) — it handles GitHub auth via browser popup, so you won't be typing
passwords or managing tokens manually for HTTPS remotes. Confirm it's active:

```bash
git config --global credential.helper
# manager or manager-core
```

## 4. Hands-on lab

**Step 1 — Install / verify Git**

```bash
git --version
# git version 2.4x.x.windows.1
```

**Step 2 — Set identity**

```bash
git config --global user.name "Ada Lovelace"
git config --global user.email "ada@example.com"
git config --global init.defaultBranch main
```

No output expected — config commands are silent on success.

**Step 3 — Create the GitHub repo**

On github.com: New repository → name it `git-course-practice` → **do not** initialize
with a README, .gitignore, or license (you want a truly empty repo so Module 01 makes
sense). Copy the HTTPS URL it gives you.

**Step 4 — Clone it locally**

```bash
cd ~/projects        # or wherever you keep code
git clone https://github.com/<your-username>/git-course-practice.git
cd git-course-practice
```

Expected output:
```
Cloning into 'git-course-practice'...
warning: You appear to have cloned an empty repository.
```
That warning is fine — expected for a fresh repo.

**Step 5 — Sanity check**

```bash
git status
```
Expected:
```
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

## 5. Break it on purpose

Try committing before setting your identity, to see the error you'll eventually hit on a
fresh machine:

```bash
git config --global --unset user.name
echo "test" > temp.txt
git add temp.txt
git commit -m "test"
```
Expected failure:
```
*** Please tell me who you are.
Run
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"
```
Fix it, then clean up:
```bash
git config --global user.name "Ada Lovelace"
git commit -m "test"
git reset --hard HEAD~1     # undo the test commit — covered properly in Module 07
rm -f temp.txt
```

## 6. Check yourself

1. What's the difference between `--global` and `--local` config, and which wins if both are set?
2. Why does Git need an email at all if it's not sending anything?
3. What would happen if you ran `git config --global user.email` on a work laptop that
   also has personal projects?

<details>
<summary>Answers</summary>

1. `--local` (repo-specific, stored in `.git/config`) overrides `--global` (stored in your
   home directory, applies to every repo you don't override). Local wins because it's more
   specific.
2. The email is embedded in every commit as author/committer identity — GitHub uses it to
   link commits to your account (matching against your registered emails), and teammates
   use it to know who to ask about a line of code.
3. Every commit in every repo, personal or work, would use that one email unless
   overridden locally per-repo — which is exactly why some people keep global set to
   personal and add a local override in work repos.

</details>

## 7. What a senior would say in review

Nobody reviews your git config, but they *will* notice if your commits show a generic
hostname email — it reads as "didn't bother to set up their machine properly" on day one.
Five minutes now saves that impression later. Also: turn on GPG/SSH commit signing
eventually (Module 19) — some companies require verified commits, and it's easier to set
up once than to retrofit across your commit history.

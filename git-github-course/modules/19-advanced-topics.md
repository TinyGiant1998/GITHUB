# Module 19 — Advanced / Good to Know

## 1. What this solves

These aren't day-one-job tools, but each one solves a specific real problem you'll
recognize when it comes up: a repo depending on another repo (submodules/subtrees), a
repo full of large binary assets that bloat every clone (LFS), needing to work on two
branches literally at once without stashing (worktrees), a repo too enormous to fully
clone (sparse checkout/shallow clones), and proving a commit genuinely came from you
(signing).

## 2. Mental model

**Submodules** — a repo-within-a-repo. The parent repo stores a pointer to an *exact
commit* of another repo, not the code itself.
```
parent-repo/
  ├── src/
  └── vendor/some-library/   ← not real files, a pointer to a specific commit
                                 of https://github.com/org/some-library
```
Teams often avoid them because that pointer doesn't auto-update, is easy to forget to
commit after updating, and `git clone` alone doesn't pull submodule content by default —
a frequent source of "why is this folder empty" confusion.

**Subtrees** — an alternative that actually copies the other repo's files into your repo
at a point in time (with history preservable), avoiding the "empty folder on clone"
problem, at the cost of a fatter repo and manually re-pulling updates.

**Git LFS (Large File Storage)** — stores large binaries (images, videos, datasets)
outside the normal Git object store, replacing them in your repo with small pointer
files, so cloning doesn't require downloading every historical version of every asset.

**Worktrees** — multiple working directories from one single `.git` repo, each checked
out to a different branch simultaneously, without stashing or duplicate cloning.
```
git-course-practice/          ← main worktree, on branch "main"
git-course-practice-hotfix/    ← second worktree, same .git data, on branch "hotfix/x"
```

**Sparse checkout / shallow clone** — for enormous repos: sparse checkout only populates
your working directory with a subset of directories; shallow clone (`--depth`) fetches
only recent history, not the entire multi-year commit log.

**Signing** — GPG or SSH-signed commits cryptographically prove a commit really came from
you (not just claims your configured name/email), shown as a "Verified" badge on GitHub.

## 3. The commands

```bash
# Submodules
git submodule add <url> path/to/submodule
git clone --recurse-submodules <url>       # pull submodule content on clone (easy to forget without this flag)
git submodule update --init --recursive     # populate submodules after a normal clone
git submodule update --remote                 # pull the submodule's latest commit on its tracked branch

# Subtrees
git subtree add --prefix=vendor/lib <url> main --squash
git subtree pull --prefix=vendor/lib <url> main --squash

# LFS
git lfs install                                # one-time, per machine
git lfs track "*.psd"                            # tell LFS which file patterns to manage
git add .gitattributes                             # the tracking rule itself must be committed
git lfs ls-files                                     # see which files are LFS-tracked

# Worktrees
git worktree add ../git-course-practice-hotfix hotfix/urgent-fix
git worktree list
git worktree remove ../git-course-practice-hotfix

# Sparse checkout / shallow clone
git clone --depth 1 <url>                           # shallow: only the latest commit's history
git clone --filter=blob:none --sparse <url>            # sparse: minimal blobs, populate directories on demand
git sparse-checkout set src/ docs/                       # after a sparse clone, choose which directories to populate

# Signing
git config --global commit.gpgsign true                # sign every commit automatically
git config --global gpg.format ssh                        # use an SSH key instead of GPG (simpler on modern GitHub)
git config --global user.signingkey <path-to-ssh-key.pub>
git commit -S -m "A signed commit"                          # sign one commit explicitly
```

## 4. Hands-on lab

**Step 1 — Add a real submodule**

```bash
cd git-course-practice
git submodule add https://github.com/octocat/Spoon-Knife.git vendor/spoon-knife
git status
```
Expected: a new `.gitmodules` file and a `vendor/spoon-knife` entry staged — note it's
tracked as a single special entry (a "gitlink"), not as a normal directory of files.
```bash
git add .gitmodules vendor/spoon-knife
git commit -m "Add spoon-knife as a submodule (practice only)"
git push
```

**Step 2 — Prove the "empty folder on clone" problem**

```bash
cd ..
git clone git-course-practice submodule-clone-test
cd submodule-clone-test
ls vendor/spoon-knife
```
Expected: **empty** — this is the exact confusion submodules cause. Fix it:
```bash
git submodule update --init --recursive
ls vendor/spoon-knife
```
Expected: now populated. Clean up the test clone:
```bash
cd ..
rm -rf submodule-clone-test
```

**Step 3 — Set up Git LFS**

```bash
cd git-course-practice
git lfs install
git lfs track "*.bin"
git add .gitattributes
git commit -m "Configure LFS tracking for .bin files"
echo "pretend binary content" > sample.bin
git add sample.bin
git commit -m "Add a sample LFS-tracked file"
git push
git lfs ls-files
```
Expected: `sample.bin` listed as LFS-tracked; on GitHub, the file's page shows "Stored
with Git LFS" instead of rendering the raw content directly.

**Step 4 — Use a worktree for real parallel work**

```bash
git worktree add ../git-course-practice-hotfix -b hotfix/parallel-test main
cd ../git-course-practice-hotfix
echo "urgent parallel fix" > parallel.txt
git add parallel.txt
git commit -m "fix: parallel hotfix without disturbing main working directory"
cd ../git-course-practice
git status
```
Expected: your original working directory is completely untouched — no stash needed, no
branch switch, genuinely two working directories from one `.git`.
```bash
git worktree list
git worktree remove ../git-course-practice-hotfix
```

**Step 5 — Shallow clone**

```bash
cd ..
git clone --depth 1 git-course-practice shallow-test
cd shallow-test
git log --oneline
```
Expected: only the single most recent commit shown — the rest of history simply wasn't
fetched.
```bash
cd ..
rm -rf shallow-test
```

**Step 6 — Sign a commit with SSH**

If you already have an SSH key for GitHub (used for cloning/pushing), reuse it for
signing:
```bash
cd git-course-practice
git config gpg.format ssh
git config user.signingkey ~/.ssh/id_ed25519.pub
echo "signed commit test" > signed.txt
git add signed.txt
git commit -S -m "A properly signed test commit"
git log --show-signature -1
```
Expected: output includes a "Good signature" line. Push and check GitHub — the commit
shows a green "Verified" badge (after adding the SSH key as a *signing* key, not just an
auth key, under GitHub Settings → SSH and GPG keys).

## 5. Break it on purpose

Update a submodule's upstream without committing the pointer change, and see the
"invisible drift" problem:

```bash
cd vendor/spoon-knife
git log --oneline -1     # note the current commit
cd ../..
git submodule update --remote vendor/spoon-knife
cd vendor/spoon-knife
git log --oneline -1     # now potentially different, if upstream moved
cd ../..
git status
```
Expected: `git status` in the parent repo shows `vendor/spoon-knife` as modified (new
commit pointer) — but if you don't `git add` and commit that change, anyone else cloning
your repo still gets the *old* pinned commit. This is the core submodule footgun: the
pointer update is itself a change that must be deliberately committed, easy to forget.

```bash
git add vendor/spoon-knife
git commit -m "Bump spoon-knife submodule to latest"
git push
```

## 6. Check yourself

1. Why does a fresh `git clone` leave a submodule's directory empty by default?
2. What's the core tradeoff between submodules and subtrees?
3. What problem does Git LFS solve that plain Git handles poorly?
4. How is a worktree different from just cloning the repo twice into two folders?
5. What does a "Verified" badge on GitHub actually prove, and what doesn't it prove?

<details>
<summary>Answers</summary>

1. A submodule is stored in the parent repo as just a pointer (commit SHA) to another
   repo — the actual files require a separate fetch (`git submodule update --init`),
   which `git clone` doesn't do automatically unless you pass `--recurse-submodules`.
2. Submodules keep the other repo's history fully separate and just reference a commit
   (lighter parent repo, but "empty on clone" confusion); subtrees actually copy the
   files into your repo's own history (no empty-folder problem, but a larger repo and
   manual re-pulling for updates).
3. Plain Git stores every version of every file forever in `.git`'s object store — large
   binaries multiply that cost across every commit that touches them. LFS stores only
   pointer files in Git itself, keeping the actual large content in separate LFS storage,
   fetched on demand.
4. A worktree shares the *same* `.git` object database and refs across multiple working
   directories — no duplicated history storage, and commits/branches are immediately
   visible between worktrees. Two separate clones are fully independent copies with no
   automatic awareness of each other.
5. It proves the commit was cryptographically signed by a key registered to that GitHub
   account — strong evidence of authenticity. It doesn't prove the *content* of the
   commit is correct or safe, only that it genuinely came from the claimed signer.

</details>

## 7. What a senior would say in review

Most teams actively avoid submodules specifically because of the two footguns you just
hit (empty on clone, silent pointer drift) — if you're reaching for one, it's worth
checking whether a package manager dependency, a subtree, or just a monorepo would solve
the same problem with less operational surprise. Worktrees and sparse checkout are the
kind of thing you won't need until a specific pain point (huge repo, genuinely needing two
branches open at once) makes them obviously worth the setup — recognizing they exist is
the goal here, not using them by default.

# Module 01 — Repo Anatomy: What a Commit Actually Is

## 1. What this solves

Every confusing Git moment — "why won't my rebase apply cleanly," "what did reset --hard
just delete," "why does this SHA look the same after I edited the file" — traces back to
not having a mental model of what a commit, tree, and blob actually are. Commands are
easy to memorize and easy to misuse without this. This module is the one piece of theory
that makes every later module make sense, so it's worth sitting with.

## 2. Mental model

Git is a content-addressed key-value store wearing a version-control costume. Four object
types, all identified by the SHA-1 hash of their content:

- **blob** — the raw content of a file (not the filename — just the bytes)
- **tree** — a directory listing: maps names → blobs (files) or other trees (subdirs)
- **commit** — a pointer to one tree (a full snapshot), plus parent commit(s), author,
  message, timestamp
- **ref** — a human-readable name (branch, tag) pointing at a commit SHA

```
commit a1b2c3d
├── tree (root)
│   ├── blob "hello.txt" content
│   └── tree "src/"
│       └── blob "main.rb" content
└── parent → commit 9f8e7d6 (previous snapshot)
```

Critically: **a commit is a full snapshot, not a diff**. Git computes diffs on the fly for
display, but what's stored is the complete tree at that point. This is why checking out
an old commit is instant regardless of how many changes came after it.

Branches are almost embarrassingly simple: a branch is a file containing one 40-character
SHA. That's it.

```
.git/refs/heads/main  →  contains: a1b2c3d4e5f6...
```

`HEAD` is one level of indirection further — it usually points at a branch, not a commit
directly:

```
HEAD → refs/heads/main → a1b2c3d4e5f6...
```

This is exactly why "detached HEAD" (Module 04) is a thing: HEAD *can* point straight at
a commit SHA, skipping the branch layer, and that's when things get interesting.

## 3. The commands

```bash
git init                       # create .git/ in the current directory
git clone <url>                # copy a remote repo + its full history, locally
git cat-file -p <sha>          # print the raw content of any object (blob/tree/commit)
git cat-file -t <sha>          # print the type of an object
git hash-object <file>         # compute the SHA a file's content would get as a blob
git rev-parse HEAD             # resolve a ref to its actual SHA
git ls-tree HEAD                # list the tree HEAD points to
```

## 4. Hands-on lab

**Step 1 — Look inside .git**

```bash
cd git-course-practice
ls -la .git
```
Expected: folders like `objects/`, `refs/`, `HEAD` (a file), `hooks/`, `config`.

**Step 2 — Make a commit, then find its object**

```bash
echo "# Git Course Practice" > README.md
git add README.md
git commit -m "Initial commit"
git log --oneline
```
Expected:
```
[main (root-commit) a1b2c3d] Initial commit
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
a1b2c3d Initial commit
```
Copy that SHA (yours will differ) for the next steps.

**Step 3 — Inspect the commit object directly**

```bash
git cat-file -p a1b2c3d
```
Expected (a plain-text object — this is really what's stored):
```
tree 8f3e9a2...
author Ada Lovelace <ada@example.com> 1700000000 +0000
committer Ada Lovelace <ada@example.com> 1700000000 +0000

Initial commit
```

**Step 4 — Follow the tree**

```bash
git cat-file -p 8f3e9a2      # use the tree SHA from step 3
```
Expected:
```
100644 blob 3b18e51...  README.md
```

**Step 5 — Follow the blob**

```bash
git cat-file -p 3b18e51
```
Expected: the literal content of README.md — `# Git Course Practice`.

**Step 6 — Confirm the ref is just a pointer**

```bash
cat .git/refs/heads/main
```
Expected: the same SHA as your commit (`a1b2c3d...` in full, 40 characters).

## 5. Break it on purpose

Prove that identical content produces identical SHAs — and that Git dedupes storage:

```bash
echo "duplicate content" > file1.txt
echo "duplicate content" > file2.txt
git add file1.txt file2.txt
git commit -m "Add two identical files"
git ls-tree HEAD
```
Expected: **the same blob SHA** listed for both `file1.txt` and `file2.txt` — two
filenames, one stored blob. This is the "content-addressed" part in action: Git doesn't
care about the filename for storage purposes, only the content.

Clean up:
```bash
git rm file1.txt file2.txt
git commit -m "Remove duplicate test files"
```

## 6. Check yourself

1. If you change one character in a file and commit, does Git store a diff or a whole
   new snapshot?
2. What's actually stored in a branch like `main`?
3. Why do two files with identical content but different names share a blob SHA?
4. What does `HEAD` point to, normally — a commit directly, or something else?

<details>
<summary>Answers</summary>

1. A whole new tree pointing at a new blob for the changed file — but trees for
   *unchanged* files/directories are reused (referenced, not recopied), so it's cheap.
2. A single 40-character SHA — the commit that branch currently points at. Nothing more.
3. Because blobs are addressed by the hash of their content only; filenames live in the
   tree object, one level up, not in the blob itself.
4. Normally a branch ref (`refs/heads/main`), which in turn points at a commit — two hops,
   not one. Detached HEAD is when it points at a commit directly.

</details>

## 7. What a senior would say in review

Nobody uses `cat-file` day to day — this module is pure "understand the machine" so that
later, when someone says "the branch is just a pointer, force-pushing just moves it," you
already believe them instead of nodding along. The number one thing this unlocks: once you
know a commit is a snapshot with parent pointers, `reflog` (Module 07) stops being magic —
it's just "show me every place HEAD has pointed," which is obviously recoverable.

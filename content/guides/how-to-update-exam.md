---
title: "How to update exam-blackout"
date: 2026-12-27T12:15:22+01:00
draft: false
url: "/exercises/exam-blackout/how-to-update/"
---
> [!WARNING]
> You're at risk of losing unstaged changes
> make sure all files are committed properly

How to update your `grader.json`, `README.md`, and `Makefile` files to the new version from the template repository.

## 1. Start with a clean working directory
```bash
git status
```

Make sure to commit or stash any uncommitted work before continuing.

## 2. Add the template remote

```bash
git remote add template https://github.com/mcp-25/exam-blackout

git remote -v
```

you should then see the new `template` remote

## 3. Fetch the template updates
```bash
git fetch template
```

## 4. Perform the merge
```bash
git merge template/main --allow-unrelated-histories --no-commit --no-ff

# Keep your local version for all the files in the repository
git restore --source=HEAD --staged --worktree -- .

# Make sure grader.json, README.md, and Makefile follow the template/main version
git restore --source=template/main --staged --worktree -- grader.json README.md Makefile
```

## 5. Review, commit and push

```bash
# Make sure no unintended change was made to your local files
git diff --cached
git status

# Commit and push
git commit -m "Merge template updates for grader.json, README.md, and Makefile"
git push
```

## 6. Changelog:
1) Fixed bugs in `Makefile` (required to pass verification and execute correctly).
2) Updated `grader.json` and `README.md` to match the template repository.

---
layout: post
title: "Git Branching Strategies for Solo Developers and Small Teams"
date: 2026-03-10
categories: [git, workflow]
tags: [git, branching, workflow, best-practices]
---

When I started using Git, I committed everything directly to `main`. It worked — until it didn't. A broken commit in the middle of a demo, or a half-finished feature polluting the main branch, are the kinds of pain that force you to think about branching strategy.

Here's what I've learned about branching — both for solo projects and small team work.

## The Core Principle

**Main should always be deployable.** If someone clones your repo and checks out `main`, it should build and work. No exceptions.

That's really the one rule that drives everything else.

## For Solo Projects: Feature Branches

Even when working alone, feature branches are worth it:

```bash
# Start a new feature
git checkout -b feature/add-dark-mode

# Work, commit, work, commit...

# When done, merge back
git checkout main
git merge --no-ff feature/add-dark-mode
git branch -d feature/add-dark-mode
```

The `--no-ff` flag creates a merge commit even when a fast-forward is possible. This preserves the context that a group of commits was a feature — useful when reading history later.

## Branch Naming Conventions

Consistent names make everything easier:

| Prefix | Purpose | Example |
|--------|---------|---------|
| `feature/` | New functionality | `feature/user-auth` |
| `fix/` | Bug fixes | `fix/login-redirect` |
| `chore/` | Maintenance | `chore/update-deps` |
| `docs/` | Documentation only | `docs/api-readme` |

## For Small Teams: GitHub Flow

[GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) is simple and effective for small teams shipping continuously:

1. `main` is always deployable
2. Create a branch for any new work
3. Open a Pull Request early (even as a draft)
4. Review, discuss, iterate
5. Merge when approved and CI passes
6. Deploy immediately

That's it. No `develop` branch, no release branches unless you need them.

## When to Use Git Flow

Git Flow adds more branches (`develop`, `release/`, `hotfix/`) and is better suited for:

- Products with scheduled versioned releases
- Teams that need a clear staging-to-production pipeline

For most web apps and student projects, it's overkill.

## My Personal Setup

For my projects I use a simplified version:

- `main` — production, always green
- `feature/*` — any new work
- PRs required even when merging my own branches (forces me to review the diff before merging)

The PR-to-yourself habit sounds weird, but it's made me catch so many silly bugs before they hit main.

## Commit Messages

Branching strategy only works if your commit messages are meaningful. I follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
feat: add dark mode toggle
fix: resolve login redirect loop
docs: update API reference
chore: bump dependency versions
```

The type prefix makes the history scannable and can be used to auto-generate changelogs.

Good branching + good commit messages = a Git history you can actually read.

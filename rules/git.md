---
trigger: model_decision
description: 'Apply when initializing or managing git repositories, branches, commits, pull requests, tags/releases, CODEOWNERS, .gitattributes, merge conflicts, uv.lock conflicts, Git LFS, secret hygiene in history, or running git commands as an agent.'
---

# Version control, branching, and release hygiene

## Branching, protection, and ownership
- Use short-lived feature/fix branches off `main` (trunk-based flow); never commit directly to `main` or force-push protected branches.
- Require pull requests with passing CI checks before merge. Use `CODEOWNERS` for sensitive paths (`alembic/versions/`, `.github/workflows/`, auth/security modules, `pyproject.toml`, `uv.lock`).
- Enforce branch and release-tag protection against deletion and history rewrites.

## Commits, signing, and hooks
- Make atomic, scoped commits using Conventional Commits (or the repo's existing style); never mix unrelated refactors with behavioral changes.
- Inspect `git status` and `git diff` before staging specific files—avoid blind `git add -A` / `git add .` that can sweep `.env`, temp files, or debug artifacts.
- Never pass `--no-verify` to bypass `pre-commit` or secret-scanning hooks.
- Sign commits and release tags (SSH or GPG) where repository policy requires provenance.

## Agent git safety
- Never run destructive commands (`git reset --hard`, `git clean -fd`, `git push --force`, `git branch -D`, or `git commit --amend` / rebase on pushed commits) without explicit user approval.
- Use `--force-with-lease` only on personal, unshared branches after explicit intent.
- Do not commit or push automatically unless requested (`AGENTS.md`).

## Conflicts, lockfiles, and repository hygiene
- Never hand-merge `uv.lock`: resolve conflicts in `pyproject.toml` first, then run `uv lock` and verify with `uv lock --check` (`tooling.md`).
- Never rewrite or reformat already-applied database migrations (`database.md`, `tooling.md`).
- Keep binaries, model weights, checkpoints, datasets, and archives out of raw Git—use versioned object storage (preferred for ML weights) or Git LFS.
- Maintain `.gitattributes` to normalize line endings (`* text=auto eol=lf`), mark binaries, and flag generated lockfiles (`uv.lock linguist-generated=true`) so diffs stay readable.
- Strip outputs from committed notebooks before staging (notebooks frequently leak secrets, tokens, or PII). If a secret ever enters Git history, **rotate and revoke it immediately** (`security.md`)—rewriting history alone is insufficient.

## Versioning and releases
- Tag releases with annotated Semantic Versioning tags (`vMAJOR.MINOR.PATCH`) from protected commits that passed CI; treat published tags and release artifacts as immutable (fix forward with a patch release rather than moving tags).
- Generate changelogs or release notes from commit/PR history, noting breaking changes and migration steps explicitly.

# Git Debugging Exercise

This repository was repaired by inspecting the existing Git history, rewriting the mixed commit on `main`, fixing incorrect content with new commits, rebasing `feature/login`, resolving conflicts, and recovering a lost commit from the reflog.

## High-Level Commands Used

- `git log --oneline --all --graph --decorate`
- `git show <commit>`
- `git reflog`
- `git restore --source <commit> --staged --worktree <file>`
- `git cherry-pick <commit>`
- `git rebase --onto main 2ee27fa`
- `git merge --no-ff feature/login`

## Findings

- Original commit `2ee27fa` (`quick fix`) mixed unrelated updates to `README.md`, `config.txt`, and `notes.txt`.
- Original commit `4a0530f` added an accidental line to `todo.txt`.
- Original commit `f6cd227` introduced a hardcoded API key in `secrets.txt`.
- Lost commit `104d95f` was found in the reflog and recovered on branch `recovered/helper-docs`.

See `TASK1_FINDINGS.md` for the detailed inspection notes.

## Fixes Applied

- Split the old `quick fix` commit into three logical commits with clearer messages.
- Removed the incorrect line from `todo.txt` as a new `fix:` commit instead of rewriting published-style history.
- Replaced the leaked API key with `API_KEY=<set-via-environment>`.
- Rebased `feature/login` onto the repaired `main`, resolved the `notes.txt` conflict by keeping both valid changes, and merged the branch back into `main`.

## Rebase vs Merge

`feature/login` was rebased onto the latest `main` first so the branch history stayed linear and easy to review. After the rebase, it was merged back into `main` with an explicit merge commit so the integration point remains visible.

For the incorrect `todo.txt` content, I used a new fix commit instead of `reset` because the task asked for a safe correction without rewriting newer history.

## Production Secret Leak Response

If this happened in production, I would:

- Revoke the exposed credential immediately.
- Rotate any dependent credentials or tokens.
- Audit logs and provider usage for abuse.
- Remove the secret from Git history with `git filter-repo` or BFG.
- Notify the team and document the incident.

## Prevention

- Require code review for history cleanup and branch integration.
- Use secret scanning and pre-commit hooks.
- Keep commits small and single-purpose.
- Prefer environment variables or a secret manager for credentials.

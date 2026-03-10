# Task 1 Findings

## Problematic Commits

- `2ee27fa` (`quick fix`)
  - Mixed unrelated changes across `README.md`, `config.txt`, and `notes.txt`.
  - This was rewritten into three logical commits on the repaired `main` branch.

- `4a0530f` (`refactor: Update todo list with progress`)
  - Added one valid checkbox update and one invalid extra line to `todo.txt`.
  - The invalid line was removed with a new follow-up fix commit to avoid rewriting later history.

- `f6cd227` (`feat: Add configuration file`)
  - Added `secrets.txt` with a hardcoded API key.
  - The current tree now uses a placeholder value instead of a real secret.

## Bonus Recovery

- `104d95f` (`feat: Add helper documentation`)
  - Found through `git reflog`.
  - Recovered to branch `recovered/helper-docs`.

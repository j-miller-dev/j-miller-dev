# <PROJECT NAME> (Freight ops | Bubbly Pups | FuelMe | Dingobet)

## What this is
<one paragraph: purpose, users, stage>

## Stack and commands
- Stack: <language/framework/db>
- Install: `<cmd>`
- Dev: `<cmd>`
- Test: `<cmd>`   (run before declaring anything done)
- Lint/typecheck: `<cmd>`

## Workflow
- Work on a branch or worktree named `claude/<topic>`. Never commit to `main`.
- Small, focused commits. Do not push or open PRs unless asked.
- Run tests and lint before saying a task is complete; report failures honestly.
- Do not skip, delete or weaken tests to get green.

## Hard limits (ask first)
- No deploys, migrations on real data, or infrastructure changes.
- No touching `.env`, secrets, credentials or production config.
- No new dependencies without saying why.
- No destructive commands (`rm -rf`, `git reset --hard`, force-push).

## Conventions
- <style, naming, folder layout, error handling>
- Prefer editing existing code over adding new files.

## Domain notes
- <business rules an agent would get wrong; e.g. freight units, rounding, GST, pricing>

## Review mode (for second-opinion agent, e.g. Codex)
- Read-only. Review the diff for bugs, edge cases, missing tests and security issues.
- Output a ranked list; do not edit files.

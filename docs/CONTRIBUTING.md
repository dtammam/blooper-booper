# Contributing

Coding standards and conventions for this project. All agents read this file.

## Language & framework

- **Language:** Shell scripts, Markdown (SDLC harness only; no application code yet)
- **Framework:** None
- **Package manager:** None (no application dependencies)

## Commands

| Action | Command |
|--------|---------|
| Build | N/A (no compiled code) |
| Test | N/A (no tests configured) |
| Lint | N/A (no linter configured) |
| Format | N/A (no formatter configured) |

## Code style

- Shell scripts use `set -euo pipefail` and POSIX-compatible syntax where possible
- Markdown follows standard formatting with ATX-style headers

## File naming

- Shell scripts: `kebab-case.sh` (e.g., `run-build-specialist.sh`)
- Markdown docs: `UPPER_CASE.md` for top-level docs, `kebab-case.md` for exec plans
- Agent/command files: `kebab-case.md`

## Git conventions

- Branch naming: `feature/<name>`, `fix/<name>`, `refactor/<name>`
- Commit messages: imperative mood, descriptive, no generic messages
- Use HEREDOC format for multi-line commit messages
- Co-author trailer: `Co-authored-by: Claude <noreply@anthropic.com>`
- Never force-push. Never use `--no-verify`.
- Stage files explicitly — never `git add .`

## Definition of done

- [ ] Code compiles/builds without errors
- [ ] All existing tests pass
- [ ] New tests cover the change
- [ ] Lint passes with zero warnings
- [ ] No TODO/FIXME introduced without a tracking issue

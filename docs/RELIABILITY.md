# Reliability

Standards for keeping this project stable and maintainable.

## Error handling

- Shell scripts use `set -euo pipefail` to fail fast on errors
- No application-level error handling patterns established yet

## Logging

- Shell scripts use `echo` for status output
- No structured logging framework established yet

## Testing strategy

- **Unit tests:** Not yet configured (establish when application code is added)
- **Integration tests:** Not yet configured (establish when application code is added)
- **E2E tests:** Not yet configured (establish when application code is added)

## Monitoring

- Not yet configured (establish when application is deployed)

## Incident response

- If a build breaks on main, fix it before any new feature work
- Tech debt items go in `docs/exec-plans/tech-debt-tracker.md`

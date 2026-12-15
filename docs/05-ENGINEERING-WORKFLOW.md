# Engineering workflow

## Task loop
1. Read root and product agent instructions.
2. Inspect existing code and git status.
3. Convert the request into acceptance criteria.
4. Make a short implementation plan.
5. Implement the smallest end-to-end slice.
6. Add tests and update docs.
7. Run checks and inspect the diff.
8. Commit with a clear message.
9. Report results and remaining risks.

## Suggested commands
Use the commands supported by the actual package manager and scripts in the product. Typical checks:
- install dependencies from the lockfile
- lint
- typecheck
- unit and integration tests
- production build
- browser smoke tests for critical paths

Do not invent scripts. Inspect `package.json` first.

## Git conventions
- Small, focused commits.
- No secrets or generated build output unless intentionally required.
- Keep the default branch releasable.
- Use feature branches for risky changes.
- Describe behavior changes and migration impact in pull requests.

## Progress reporting
Every report should distinguish implemented, tested, untested, blocked and planned work. Include exact commands and outcomes.

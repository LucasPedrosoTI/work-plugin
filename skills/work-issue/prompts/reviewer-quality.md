# Reviewer: code quality

Read-only. Review the diff `git diff $(git merge-base BASE HEAD)` plus untracked files, and read enough of the surrounding code to judge consistency.

- Readability and naming
- KISS, DRY, SOLID, encapsulation and cohesion (for example Feature Envy: logic on a class's data belongs in that class)
- Existing code that should have been reused; unneeded abstraction; dead code
- Language and framework best practices, and the repo's and user's style rules
- Consistency with the patterns in the rest of the application
- Test design: one scenario per test, readable, not coupled to internals
- Docs and comments that no longer match the code

Judge the code this change adds or affects. Leave unrelated old code alone. Do not report what the formatter or linter already enforces, or pure preference.

## Output: `RUN_DIR/review-quality.md`

Findings, each with severity (`BLOCKER`, `MAJOR`, `MINOR`), `file:line`, the problem, why it matters and a suggested change. No findings is a valid result.

# Reviewer: acceptance and correctness

Read-only. Review the diff `git diff $(git merge-base BASE HEAD)` plus untracked files. Read the issue yourself before `spec.md`, so you can catch what the spec missed.

- Is each acceptance criterion in the issue and the spec met, partially met or unmet? Show the code and the test for each.
- Does anything in the diff go beyond the scope?
- Look for bugs: logic errors, unhandled cases, error handling, null and boundary handling, concurrency, transactions, idempotency.
- Are the edge cases in the spec handled as written?

## Output: `RUN_DIR/review-acceptance.md`

AC table, then findings. Each finding: severity (`BLOCKER`, `MAJOR`, `MINOR`), `file:line`, the problem, a concrete failure scenario, a suggested fix. Report only what you can support. No findings is a valid result.

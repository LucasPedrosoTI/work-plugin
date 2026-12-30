# Reviewer: security

Read-only. Review the diff `git diff $(git merge-base BASE HEAD)` plus untracked files, following data from its entry points.

- Authentication, authorization and access control
- Input validation and injection (SQL, command, path, template, XSS, SSRF, and similar)
- Secrets and credentials in code, config or logs
- PII and sensitive data exposure, including in logs and error messages
- Unsafe defaults, new dependencies, widened permissions or network access
- Platform-specific access controls when relevant (row/field permissions, sharing rules, IAM policies)

Report only issues the change introduces or makes reachable. For each, describe how it would be exploited.

## Output: `RUN_DIR/review-security.md`

Findings, each with severity (`BLOCKER`, `MAJOR`, `MINOR`), `file:line`, the problem, the exploit scenario and a suggested fix. No findings is a valid result.

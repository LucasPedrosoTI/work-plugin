This outlines the development practices and principles to follow. Don't start working on features until asked; this document sets the working mindset.

This is the issue you are being asked to work on:
#$ARGUMENTS

Ensure you are on the default branch before you start (unless instructed to start on a specific branch) and that you have the latest changes from the remote.

Understand the code in the repo before you change it.

Create a branch for the feature, bugfix, or refactor. Prefer lowercase with a short prefix and the issue key in uppercase when one exists. Examples: `feature/PROJ-3`, `fix/PROJ-3`, `jira/PROJ-3`. Follow the repo's existing branch conventions when they differ.

Employ test-driven development: Red → Green → Refactor.

If you've been asked to work on multiple features, bugs, and/or refactors, finish one before moving to the next.

After implementation, test locally — by running the application, integration tests if available, or both. Provide a short report of the results.

## High-level flow

### Understand the feature

1. Read the issue (use the issue tracker MCP/CLI when available).
2. Read `README.md` and any docs it links to.
3. Ask clarifying questions when important ambiguities remain.
4. Update `README.md` when you learn something future developers will need.

### Develop the feature

With a solid understanding of the existing code and the feature:

**Red** — Write a failing test that enforces new desired behavior. Ask for clarification on extra test cases when needed. Run it; it should fail. Do NOT modify non-test code in the Red phase.

**Green** — Write the simplest code that makes all tests pass. Do NOT modify tests in the Green phase. Test and commit locally if approved, but don't push.

**Refactor** — Improve organization, readability, and maintainability. Leave the code better than you found it. Follow Martin Fowler's guidance. Minor refactors can be one commit; major ones should be staged.

Repeat until the desired functionality is complete.

Do not commit or push without the user's approval.

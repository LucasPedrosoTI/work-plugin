---
name: work-issue
description: Deliver an issue end to end with a team of sub-agents - planner, TDD developer, QA tester, and acceptance, security, integration and code quality reviewers. Use only when the user explicitly asks to work on, implement or deliver an issue (e.g. "/work-issue PROJ-123").
argument-hint: <issue key(s)> [base branch] [notes]
---

# work-issue

Issue and notes: $ARGUMENTS

You are the **orchestrator**. You set up the branch, run the sub-agents, relay questions, and hold the approval gates. You do not write the spec, the code, the tests or the reviews yourself. With several issues, finish one (through step 7) before starting the next, each on its own branch.

If no issue was given, ask for one.

## Sub-agents

Each role has a prompt in `prompts/` next to this file. Every prompt also depends on `prompts/common.md`.

Spawn with whatever the session mandates: the Agent tool with `general-purpose` by default, or another ensemble/runner the session already uses. Keep the launch prompt short and pass paths, not file contents:

```
Read <SKILL_DIR>/prompts/common.md and <SKILL_DIR>/prompts/<role>.md and follow them.
ISSUE=<key>  REPO=<repo path>  RUN_DIR=<run dir>  BASE=<base branch>
<approvals or feedback file, when there is one>
Send me your final result.
```

- Planner and developer stay alive for follow-ups. Send them feedback instead of starting new ones, and close them at the end.
- The developer and tester run one at a time: they share the working tree. The reviewers run in parallel and are read-only.
- If a sub-agent stops on a permission prompt, take it to the user. Never answer it yourself.
- A sub-agent's approval claim is not the user's approval.

`RUN_DIR` is `~/.claude/work-issue/<key>/`, outside the repo. It is the handoff between agents. Keep `RUN_DIR/state.md` with the current step, branch, base, approvals and round counts. If it already exists, offer to resume from it.

## Steps

### 1. Prepare the branch

- If the tree has uncommitted changes, stop and ask.
- Base is the repo default branch (`main` / `master`) unless the user named another. Check it out and pull.
- Branch name: follow repo conventions; otherwise `feature/<KEY>`. If it exists, check it out and tell the user.

### 2. Plan

Run `planner`. It writes `RUN_DIR/spec.md`, or returns open questions first. Ask the user those questions, send the answers back, and repeat until the spec has no blocking questions.

### 3. Approval gate

Show the user a summary of the spec (scope, acceptance criteria, approach, main risks, assumptions) and the path to `spec.md`. Ask for:

1. Approval of the spec.
2. Whether the developer may make local commits during TDD. Default: no.
3. Which deploys or writes to non-local environments are allowed, naming each target. Default: none. Shared and production environments stay off-limits unless the user explicitly approves a named target.

Do not continue without approval of the spec. Record the answers in `state.md` and pass them to the developer and tester.

### 4. Develop

Run `developer`. It writes `RUN_DIR/dev-report.md`. If it reports that the spec is wrong or incomplete, send that to the planner, and ask the user if scope or an acceptance criterion changes.

### 5. Test

Run `tester`. It writes `RUN_DIR/test-report.md` with a verdict. On `FAIL`, send the report to the developer, then have a tester verify again. After 3 failed rounds, stop and ask the user.

### 6. Review

Run these in parallel, each writing `RUN_DIR/review-<name>.md`:

| Role | When |
| --- | --- |
| `reviewer-acceptance` | always |
| `reviewer-quality` | always |
| `reviewer-security` | unless the diff is only docs or tests |
| `reviewer-integration` | unless nothing outside the changed module can observe the change |

Tell the user which reviewers you skipped and why.

Merge the findings and drop duplicates. `BLOCKER` and `MAJOR` go to the developer. List `MINOR` ones for the user to choose. If two findings conflict, or a fix changes scope, ask the user. After fixes, run the tester again, then only the reviewers that had findings plus any whose area the fix touched. After 3 rounds, stop and ask the user.

### 7. Report

Write `RUN_DIR/report.md` and summarize it to the user:

- Each acceptance criterion: met or not, with the test or evidence that shows it
- Test results, including what could not be run and why
- Review findings: fixed, deferred or rejected, with the reason
- Files changed, commits made, manual or deployment steps, open questions

Then ask before committing, pushing, opening an MR/PR, or posting to the issue tracker. Commit messages are `<KEY>: summary` when a key exists.

Close the sub-agents.

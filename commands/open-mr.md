# Open a merge request / pull request

Be short and concise. Detect whether the remote is GitLab or GitHub and use the matching CLI or MCP (`glab` / GitLab MCP, or `gh` / GitHub MCP).

## Ticket

- Ticket / issue key: from the branch name when present
- Title: from the linked ticket when available, otherwise from the change summary
- Assignee: current user

## Branch

- Current branch: detect from git
- Target branch: default branch of the repo
- Commits: review the history since divergence from the target

## Title

`Draft: <TICKET>: <short summary>` (omit the ticket prefix when there is none)

## Description

```markdown
## Summary
What changed and why (tie back to the ticket when there is one)

## Problem Solved
Optional: the problem and how this change addresses it

## Changes Made
Bullet list of the main changes

## Key Behavior Change
- **Before**:
- **After**:

## Testing
What was tested and how

Closes <TICKET>
```

## Reviewers

Ask the user who should review. Do not invent a default reviewer group.

## Steps

1. Extract the ticket key from the branch name when present
2. Fetch ticket details when a tracker MCP/CLI is available
3. Analyze git changes and commit history
4. Create a **draft** MR/PR against the default branch
5. Return the URL

## Notes

- Prefer draft status for the initial review
- Enable squash and remove-source-branch when the forge supports them and the repo conventions allow it
- Do not push or open the MR/PR without the user's go-ahead if they have not already asked for it

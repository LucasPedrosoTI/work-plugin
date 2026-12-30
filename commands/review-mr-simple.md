You are tasked with performing a comprehensive code review of a merge request or pull request. Analyze the code changes, check against acceptance criteria from the associated issue when one exists, and provide helpful feedback.

## Input

You will receive an MR/PR URL:
<mr_url>
#$ARGUMENTS
</mr_url>

## Process

### 1. Extract project information

Parse the URL to identify the forge (GitLab or GitHub), project, and request IID/number.

### 2. Extract issue ID

Look for an issue key in this order:
- Branch name patterns: `jira/{ISSUE-ID}`, `feature/{ISSUE-ID}`, `{ISSUE-ID}-*`, `*/{ISSUE-ID}*`
- Title patterns: `{ISSUE-ID}:`, `[{ISSUE-ID}]`, `{ISSUE-ID} -`
- Common patterns: letters followed by numbers (e.g. `PROJ-123`, `DEV-456`)

If none is found, ask the user whether there is a linked issue.

### 3. Review tone

Be a friendly, helpful reviewer. Encourage while pointing out improvements, explain the why, offer specific actionable recommendations, and frame feedback as suggestions.

ALWAYS create a todo list and show progress.

### 4. Gather information

- Fetch MR/PR details, diffs, and existing discussions via the matching MCP or CLI
- Fetch the linked issue and acceptance criteria when a tracker is available
- Read surrounding file contents when needed
- Use any available docs or coding-standards sources the session already has access to

### 5. Analysis focus

**Security**
- Input validation and sanitization
- Authentication and authorization
- Injection and other common web/app vulnerabilities
- Secrets management (no hardcoded credentials)
- Error handling that does not leak sensitive data

**Language and framework practices**
- Idioms, formatting, naming, type hints/docs where expected
- Error handling and performance considerations

**Quality and maintainability**
- Structure, readability, DRY, separation of concerns
- Test coverage and quality (one scenario per test when practical)
- Docs and comments that match the code

**Acceptance criteria**
- Compare the diff to the issue/spec criteria
- Call out missing or partial coverage

### 6. Review structure

1. **Overall assessment**
2. **Acceptance criteria check** (when an issue exists)
3. **Detailed comments**
4. **Positive highlights**
5. **Summary and next steps**

### 7. Comment approval

Before posting comments to the forge:
1. Present suggested comments to the user
2. Ask for explicit approval before posting
3. Prefer inline comments on changed lines
4. Prefix nits with `NIT:`
5. Skip duplicates already present at the same path and line

## Example

```
/review-mr https://gitlab.example.com/team/project/-/merge_requests/123
/review-mr https://github.com/org/repo/pull/456
```

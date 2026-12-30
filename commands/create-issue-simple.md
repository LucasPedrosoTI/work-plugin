Create a new issue tracker ticket (Jira by default, or the tracker the project uses):

<feature_description>
#$ARGUMENTS
</feature_description>

Details:
- Project Key: ask the user if not clear from the repo or prior context
- Issue Type: Assign `Bug`, `Improvement`, `New Feature`, or `Task` based on the nature of the issue
- Summary: short summary of the issue
- Description: generate from the summary and any provided documentation. Keep it short.
  Suggested structure: Problem Description, Acceptance Criteria, Relevant Links
- Epic / parent: include only if the user names one or context makes it obvious
- Required custom fields: if the tracker rejects create for missing fields, discover the field IDs (do not hardcode) and retry. For Bugs that require an Environment field, ask when unclear rather than guessing

Optionally, you can receive additional context:
<additional_context>
#$ARGUMENTS
</additional_context>

Analyze the additional context. If it describes a problem that needs a solution, add a short suggestion section with options.

Always return a clickable link to the created ticket.

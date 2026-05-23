---
name: create-issue
description: Capture product and engineering work signals as GitHub issues with the needs-triage label.
---
# Create Issue
Capture the user's signal as a GitHub issue without triaging it. Preserve the idea and apply the `needs-triage` label. Add either `enhancement` or `bug` label to all issues.

## Workflow

1. Capture the signal:
   - Preserve the user's wording where practical.
   - Include only obvious context already present in the conversation or request.
2. Draft a lightweight issue:
   - Use a concise descriptive title.
   - Keep the body short.
   - Include source context, examples, links, screenshots, or reproduction notes if the user provided them.
3. Create the GitHub issue:
   - Use `gh` CLI
   - add the `needs-triage` label
   - add the `enhancement` or `bug` label depending on the context

## GitHub Tooling

When using `gh` CLI:

```bash
gh issue create  --title "Title" --body-file /tmp/issue.md --label needs-triage
gh issue create  --title "Title" --body "Issue Body here" --label needs-triage
```

## Output Back To User

After filing the issue, report:

- GitHub issue URL.
- Title.
- Any creation or labeling failure.


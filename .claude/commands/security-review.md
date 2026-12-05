---
description: Run the security engineer (threat-model | baseline | review) and file findings as Jira bugs
argument-hint: "<threat-model SCRUM-<epic> | baseline | review [SCRUM-<epic>]>"
---

Input: $ARGUMENTS (default: `review`)

1. Delegate to `security-engineer` with the requested mode and Epic key (if any).
2. If it reports findings, delegate them to `bug-reporter` (label `security`).
3. If it reports missing security acceptance criteria, delegate them to `requirements-author` for the Epic.
4. Print the release recommendation (Go / Go with conditions / No-go) and the list of created Jira keys.

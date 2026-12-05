<!-- Jira: Task | parent: <Epic> | labels: bug, sev<1-4> [, security] | link: relates to <Story>
     Summary: "[BUG] <component>: <observed behaviour>"  (security: "[BUG][SEC] …") -->

## Summary
<One sentence.>

## Violated requirement
SCRUM-<story> **AC<k>**: "<quote the criterion>"

## Environment
- Env: staging / prod · URL: …
- Commit: `<sha>` · Image digest: `<sha256:…>`
- Found by: qa-tester / security-engineer / monitoring / user

## Steps to reproduce
1. …
2. …

## Expected
…

## Actual
…

## Evidence
- Test: `tests/acceptance/test_scrum_<n>.py::<test>`
- Request/response (redacted): …
- Logs / run URL: …

## Severity rationale
sev<k> because …

## Reproduced by bug-reporter
Yes / No (details)

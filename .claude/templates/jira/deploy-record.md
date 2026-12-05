<!-- Jira: comment on the Epic and each released Story, posted by deployer -->

## Deployment — <env> — <yyyy-mm-dd hh:mm UTC>
| Field | Value |
|---|---|
| Environment | dev / staging / production |
| Commit | `<sha>` (<PR link>) |
| Image digest | `sha256:…` |
| Workflow run | <URL> |
| CI + security scans | <links> — green |
| Approved by (G3, prod only) | <GitHub user> at <time> |
| Health check | /health 200, /ready 200 |
| Rollback target | task definition `<family>:<rev>` |
| Stories included | SCRUM-<n>, … |
| Bugs fixed | SCRUM-<b>, … |

<!-- Jira: Task | parent: <Epic> | labels: infra | Summary: "Infra: <what>" -->

## Why
<Which Stories/NFRs need this.>

## Design decisions
| Decision | Choice | Reason |
|---|---|---|
| Compute | ECS Fargate / Lambda | … |
| Data store | … | … |
| Exposure | Public ALB + WAF / internal | … |

## Resources (per environment)
- Added: …
- Changed: …
- Destroyed: … (must be empty unless explicitly intended)

## Security baseline checklist
- [ ] Private subnets for compute/data
- [ ] TLS 1.2+ on ALB; HTTP→HTTPS
- [ ] KMS encryption at rest; S3 public access blocked
- [ ] Least-privilege IAM; no `*:*`
- [ ] Secrets in Secrets Manager
- [ ] Logs with retention; alarms to SNS
- [ ] OIDC role scoped to repo + environment
- [ ] Tags applied
- [ ] checkov clean (or documented skips)

## Cost estimate
~ <amount>/month per environment (rough).

## Gate G2
PR: <link> · Plan: <link to CI run> · Approved by: <human> · Applied: <run links per env>

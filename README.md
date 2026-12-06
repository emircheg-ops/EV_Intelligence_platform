# EV Intelligence Platform

Multi-agent research, comparison and decision-support system for electric vehicles.

- **Requirements:** Jira Epic [SCRUM-33](https://emircheg.atlassian.net/browse/SCRUM-33) (source of truth). Reference copy: [`docs/project-description.md`](docs/project-description.md).
- **API:** GraphQL only, at `/graphql` — see [ADR 0001](docs/decisions/0001-graphql-api.md) and "API conventions (GraphQL)" in [`CLAUDE.md`](CLAUDE.md).
- **Built by:** ten Claude Code delivery agents with three human approval gates (below).

## Delivery agents

| # | Agent | Job |
|---|---|---|
| 1 | `requirements-author` | Idea → Jira Epic + Stories with Given/When/Then ACs |
| 2 | `requirements-analyst` | Independent review; posts gaps; `analysis-passed` / `analysis-gaps` |
| 3 | `infra-engineer` | Terraform for AWS (ECS Fargate default); PR with plan |
| 4 | `python-developer` | Python GraphQL API (Strawberry on FastAPI), test-first, PR per Story |
| 5 | `deployer` | GitHub Actions CI/CD; dev → staging → prod (gated) |
| 6 | `qa-tester` | Black-box acceptance tests vs ACs on staging; traceability |
| 7 | `bug-reporter` | Deduplicated, reproducible bug Tasks with severity |
| 8 | `bug-fixer` | Failing test first, minimal fix, PR |
| 9 | `security-engineer` | Threat models, security posture, scanning, review |
| 10 | `compliance-officer` | SOC 2 + ISO 27001 control mapping and evidence |

**Gates:** G1 requirements (`req-approved` label on the Epic) · G2 infra (PR merge + GitHub `infra-<env>` approval) · G3 production (GitHub `production` environment approval).

## Quick start
```bash
git clone https://github.com/emircheg-ops/EV_Intelligence_platform && cd EV_Intelligence_platform
claude            # approve the "atlassian" MCP server when asked
/mcp              # sign in to Atlassian
# fill in AWS account IDs and region in CLAUDE.md
/pipeline resume SCRUM-33
```

Other commands: `/bugfix`, `/security-review <threat-model|baseline|review>`, `/compliance-check [period]`.

## Repository layout
```
CLAUDE.md                     shared conventions for all agents
.mcp.json                     Atlassian Rovo MCP server (Jira)
.claude/agents/               the 10 delivery agents
.claude/commands/             /pipeline /bugfix /security-review /compliance-check
.claude/templates/jira/       Jira description/comment templates
.claude/settings.json         permissions (apply/destroy/force-push/merge denied)
.github/                      workflows (created by deployer/security agents), PR template
src/ev_intelligence/          application code
tests/                        unit, integration, acceptance, evaluation, fixtures
infra/terraform/              modules/ and envs/{dev,staging,prod}
docs/                         project description, ADRs (docs/decisions/0001-graphql-api.md, …)
```

## One-time setup (before the first real run)
1. Branch protection on `main`: PR required, 1 approval, status checks, no force push.
2. GitHub environments: `dev`, `staging`, `production` (required reviewers), `infra-dev`, `infra-staging`, `infra-prod` (reviewers on staging/prod).
3. Dependabot, secret scanning with push protection, code scanning.
4. AWS per account: Terraform state bucket, GitHub OIDC provider, deploy role + terraform role + read-only plan role (see "AWS auth from CI" in `CLAUDE.md`); set variable `AWS_ROLE_ARN` in each of the six GitHub environments.
5. Local tools: Claude Code, `gh`, Python 3.12+, Terraform 1.10+, `ruff`, `mypy`, `pytest`, `bandit`, `pip-audit`, `semgrep`, `gitleaks`, `trivy`, `checkov`, `tflint`.

## Repository settings (checked 2026-12-06)

| Setting | State |
|---|---|
| Branch protection on `main` | PR required, 1 approval, stale approvals dismissed, no force push, no deletion |
| Admin bypass | Allowed while working solo; an admin merge counts as the human review — use it only after reviewing |
| Required status checks | Off until `ci.yml` and `security.yml` exist; then require `ci` and `security` |
| Environments | `dev`, `staging`, `production`*, `infra-dev`, `infra-staging`*, `infra-prod`* (* required reviewer) |
| Secret scanning + push protection | On |
| Dependabot security updates | On (alerts: confirm in Settings → Code security) |
| Auto-delete head branches after merge | On |
| Code scanning | Turn on when `security.yml` uploads SARIF |
| `AWS_ROLE_ARN` per environment | Not set yet (needs AWS setup) |

Full guide: *Agent Delivery Pipeline — Setup & Usage Guide* (Claude doc).

# EV Intelligence Platform — conventions for the delivery agents

This repository is built and run by a team of Claude Code subagents (see `.claude/agents/`).
Every agent reads this file. Keep it accurate: it is the single source of truth for shared conventions.

## Product

- **What:** a multi-agent research, comparison and decision-support system for electric vehicles (EV comparison, TCO, evidence-backed recommendations).
- **Source of truth for requirements:** Jira Epic **SCRUM-33 "EV Intelligence Platform - Idea"** and its child Stories. `docs/project-description.md` is a read-only copy of the original project description for reference; if it disagrees with Jira, Jira wins.
- **API (decided):** the client-facing API is **GraphQL** — see "API conventions" below and `docs/decisions/0001-graphql-api.md`. No public REST endpoints except `/health` and `/ready`.
- **Product stack (from the project description; confirm the rest in Sprint 0):** Python + FastAPI hosting a GraphQL API, Claude Agent SDK for the product's own research agents, PostgreSQL (+ pgvector), S3, SQS/EventBridge, ECS Fargate, Secrets Manager, CloudWatch + OpenTelemetry.
- Do not confuse the two kinds of agents: `.claude/agents/` are the **delivery** agents that build this repo; the product's **runtime** agents (Research Supervisor, Market Research, Specification Analyst, Charging Specialist, Financial Analyst, Reliability & Warranty Analyst, Critic, Recommendation) are application code under `src/ev_intelligence/`.

## Systems

| What | Where |
|---|---|
| Requirements, bugs, security posture, compliance evidence | Jira Cloud — site `emircheg.atlassian.net`, cloudId `faf6e2ec-3c83-40cf-8d93-fe822c8abae9`, project **SCRUM** |
| Code, IaC, CI/CD | This GitHub repository; GitHub Actions |
| Cloud | AWS, region `eu-central-1` (change here if needed); accounts: `dev`, `staging`, `prod` (fill in IDs below) |
| Jira access | Atlassian Rovo MCP server, configured in `.mcp.json` as `atlassian` → tools `mcp__atlassian__*` |

AWS account IDs (fill in): dev `TODO`, staging `TODO`, prod `TODO`.

> Confluence is **not** used. Everything that would normally live on a wiki lives in Jira issue descriptions and comments.

## Jira model (project SCRUM)

Issue types available: **Epic, Story, Task, Subtask**. There is no Bug type, so:

| Concept | Jira representation |
|---|---|
| Feature / requirement set | Epic, label `req` |
| Requirement | Story under the Epic, label `req` |
| Requirements analysis feedback | Comment on the Epic (template `analysis-feedback.md`) |
| Infrastructure change | Task, label `infra`, child of the feature Epic |
| Bug | Task, labels `bug` + one of `sev1` `sev2` `sev3` `sev4`, summary prefixed `[BUG]` |
| Security finding | Task, labels `bug` `security` + severity |
| Threat model | Task, label `threat-model`, child of the feature Epic |
| Security posture | Epic **"Security Posture"**, label `security-posture`; one Task per control, label `security-control` |
| Compliance | Epics **"Compliance – SOC 2"** and **"Compliance – ISO 27001"**, label `compliance`; one Task per in-scope control, labels `compliance-control` + `soc2` or `iso27001` + control id (e.g. `soc2-CC8.1`, `iso-A.8.32`) |
| Test report | Comment on the Epic (template `test-report.md`) |
| Deployment record | Comment on the Epic and each released Story (template `deploy-record.md`) |

Templates live in `.claude/templates/jira/`. Always use them; write descriptions in Markdown.

### Workflow statuses (SCRUM)

`To Do` → `In Progress` → `In Review` → `UAT` → `Done`

| Status | Meaning in this pipeline |
|---|---|
| To Do | Written; not started |
| In Progress | An agent or person is working on it |
| In Review | Pull request open / awaiting human gate |
| UAT | Deployed to **staging**, under acceptance testing |
| Done | Accepted by QA **and** released to production |

### Labels used by the pipeline

`req`, `req-approved`, `postMVP`, `analysis-gaps`, `analysis-passed`, `infra`, `bug`, `sev1`–`sev4`, `security`, `threat-model`, `security-posture`, `security-control`, `compliance`, `compliance-control`, `soc2`, `iso27001`, `qa-passed`, `qa-failed`, `gate-pending`, `released`.

### Release scope: `postMVP`

An Epic labelled `postMVP` is **out of scope for the MVP** (e.g. SCRUM-34 "Make a purchase for me").

- Agents may read it, comment on it and refine its requirements (requirements-author / requirements-analyst) when a human asks.
- No threat model, infrastructure, code, tests or deployment work starts on a `postMVP` Epic or its Stories, even if it carries `req-approved`.
- Only a human removes the `postMVP` label. Agents never add or remove it.

## Human approval gates

Agents must stop and wait at these gates. They never approve on a human's behalf.

1. **G1 – Requirements**: after the analyst reports `analysis-passed`, a human adds label `req-approved` to the Epic. No infra or code work starts on an Epic without it.
2. **G2 – Infrastructure**: the infra agent opens a PR with a Terraform plan. A human reviews and merges; `terraform apply` runs only in GitHub Actions behind the `infra-<env>` environment with required reviewers. Local `terraform apply` is denied in `.claude/settings.json`.
3. **G3 – Production deploy**: deploys to `production` run only through the GitHub environment `production`, which has required reviewers. Agents may trigger the workflow; a human approves it in GitHub.

## Engineering conventions

- **Language**: Python 3.12+, FastAPI (as the ASGI host), Strawberry GraphQL, Pydantic v2, SQLAlchemy 2 (if a DB is needed). Packaging with `pyproject.toml`.
- **Quality**: `ruff` (lint + format), `mypy --strict` on `src/`, `pytest` with `pytest-cov` (≥ 80 % line coverage on changed code).
- **Layout**:
  ```
  src/ev_intelligence/  application code (package `ev_intelligence`)
  tests/unit/           developer tests
  tests/integration/    developer tests against local containers
  tests/acceptance/     QA tests, one file per Story, mapped to Jira keys
  tests/evaluation/     benchmark / evaluation cases for agent output quality
  tests/fixtures/       shared test data (synthetic or properly licensed only)
  docs/                 project description, ADRs in docs/decisions/
  infra/terraform/      modules/ and envs/{dev,staging,prod}/
  .github/workflows/    ci.yml, security.yml, infra.yml, deploy.yml
  Dockerfile
  ```
- **Traceability**: every test that proves an acceptance criterion carries `@pytest.mark.req("SCRUM-<n>", "AC<k>")`.
- **Branches**: `feature/SCRUM-<n>-<slug>`, `fix/SCRUM-<n>-<slug>`, `infra/SCRUM-<n>-<slug>`. Never commit to `main`.
- **Commits**: Conventional Commits with the Jira key, e.g. `feat(research): add createResearchJob mutation [SCRUM-42]`.
- **PRs**: title starts with the Jira key; body links the issue and lists acceptance criteria covered. Every PR needs one human approval (branch protection).
- **Compute**: ECS Fargate behind an ALB by default. Lambda only for event-driven/background functions when the requirement justifies it; record the decision in the infra Task.
- **Secrets**: AWS Secrets Manager only. Never put secrets in code, Terraform variables files, workflow files or Jira.
- **AWS auth from CI**: GitHub OIDC → IAM role, no long-lived access keys. Three roles per AWS account: a deploy role and a terraform role, each trusted **only** by its GitHub environment, plus a read-only plan role (below) (`sub` = `repo:emircheg-ops/EV_Intelligence_platform:environment:<name>`); every GitHub environment stores its role ARN as the variable `AWS_ROLE_ARN`:

  | GitHub environment | AWS account | Role | Used by | Required reviewer |
  |---|---|---|---|---|
  | `dev` | dev | deploy role (ECR push, ECS deploy) | `deploy.yml` | no |
  | `staging` | staging | deploy role | `deploy.yml` | no |
  | `production` | prod | deploy role | `deploy.yml` | **yes (G3)** |
  | `infra-dev` | dev | terraform role (apply) | `infra.yml` | no |
  | `infra-staging` | staging | terraform role | `infra.yml` | **yes (G2)** |
  | `infra-prod` | prod | terraform role | `infra.yml` | **yes (G2)** |

  Terraform `plan` on pull requests uses a separate read-only plan role per account, trusted by `repo:emircheg-ops/EV_Intelligence_platform:pull_request`.
- **Tags on every AWS resource**: `project`, `env`, `owner`, `jira-epic`, `data-classification`, `managed-by=terraform`.

## API conventions (GraphQL)

- **One endpoint:** `POST /graphql` (GraphQL over HTTP, JSON). Subscriptions over WebSocket at `/graphql` using the `graphql-transport-ws` protocol. `GET` queries are disabled (CSRF).
- **Library:** Strawberry, code-first, mounted in FastAPI with `GraphQLRouter`. The schema is exported to `schema.graphql` in CI and changes to it are reviewed in the PR.
- **Shape:** `Query`, `Mutation`, `Subscription` as in `docs/project-description.md` §11 (e.g. `createResearchJob`, `answerClarification`, `updateScenarioAssumptions`, `rerunComparison`, `approveReport`, `researchJobUpdated`). Long-running work is asynchronous: a mutation returns a job immediately; progress via `researchJobUpdated` subscription or polling `researchJob(id)`.
- **Inputs:** every mutation takes a single `input` object type; every mutation that creates or reruns work accepts an `idempotencyKey`.
- **Lists:** cursor pagination (Relay-style connections: `edges`, `node`, `pageInfo`, `first`/`after`) with a maximum page size of 100.
- **Errors:** expected business errors are returned as typed results (union of success type and error types, e.g. `ValidationError`, `NotFoundError`); unexpected errors use the top-level `errors` array with `extensions.code` (`UNAUTHENTICATED`, `FORBIDDEN`, `BAD_USER_INPUT`, `INTERNAL`). Never return stack traces, SQL, or internal IDs that are not part of the schema.
- **Security:** authentication on the request context; authorization checked in resolvers **and** the service layer (field-level where data is user-scoped); query depth limit 10, complexity/cost limit, alias and batch limits; introspection disabled outside `dev`; per-user rate limiting; no chain-of-thought or hidden model reasoning in any field.
- **Versioning:** no URL versions; evolve additively and mark removals with `@deprecated(reason: ...)` for at least one release.
- **Testing:** acceptance tests send GraphQL operations to `${BASE_URL}/graphql`; assert on `data` and on absence/presence of `errors`.

## Agent handoffs

Agents do not call each other. The main session (or `/pipeline`) orchestrates and passes Jira keys between them. Each agent ends its run with a short **Handoff** block:

```
## Handoff
- Result: <one line>
- Jira: <keys created/updated>
- Next agent: <name> | HUMAN GATE <G1|G2|G3>
- Blockers: <none | list>
```

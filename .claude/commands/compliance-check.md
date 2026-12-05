---
description: Run a SOC 2 + ISO 27001 readiness check with evidence collection in Jira
argument-hint: "[period, e.g. last 30 days] [SCRUM-<epic> to scope to one release]"
---

Input: $ARGUMENTS (default period: last 30 days, whole repository)

1. Delegate to `compliance-officer` with the period and scope.
2. Route technical gaps it reports: IaC → `infra-engineer`; CI/CD or environment protection → `deployer`; scanning/posture → `security-engineer`. Only open work items for them; do not let them change anything without the normal gates.
3. Print: controls tested, ratings summary, top 5 gaps with owners and Jira keys, and the reminder that this is an internal readiness assessment, not a certification.

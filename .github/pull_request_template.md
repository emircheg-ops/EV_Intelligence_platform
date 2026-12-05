## Jira
SCRUM-<n>: <link>

## Summary
<What changed and why.>

## Acceptance criteria covered
| AC | Test(s) |
|---|---|
| AC1 | `tests/...::test_...` |

## Checklist
- [ ] Tests tagged with `@pytest.mark.req("SCRUM-<n>", "AC<k>")`
- [ ] `ruff`, `mypy`, `pytest --cov`, `bandit`, `pip-audit` pass locally
- [ ] No secrets, credentials or personal data in code, logs or this PR
- [ ] Infra changes (if any) are in a separate `infra/` PR with a Terraform plan

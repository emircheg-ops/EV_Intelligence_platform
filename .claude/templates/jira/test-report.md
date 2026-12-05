<!-- Jira: comment on the Epic, posted by qa-tester -->

## Acceptance test report — <Epic key> — <date>
Environment: staging · URL: <…> · Commit: `<sha>` · Image: `<digest>` · CI run: <link>

**Result:** <n> passed · <n> failed · <n> ACs untested → <qa-passed | qa-failed>

## Traceability matrix
| Story | AC | Test(s) | Result |
|---|---|---|---|
| SCRUM-<n> | AC1 | `test_scrum_<n>.py::test_ac1_…` | ✅ |
| SCRUM-<n> | AC2 | `…` | ❌ → bug SCRUM-<b> |

## NFR checks (indicative)
| NFR | Target | Measured | Result |
|---|---|---|---|
| p95 latency | ≤ <x> ms | <y> ms (n=200) | |
| Security headers / TLS | HSTS, no banners, TLS1.2+ | | |
| Error leakage | none | | |

## Bugs raised
- SCRUM-<b> (sev<k>) …

## Not tested / limitations
- …

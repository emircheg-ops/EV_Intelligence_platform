<!-- Jira: Task | parent: <Epic> | labels: threat-model, security | Summary: "Threat model: <feature>" -->

## Data flow
Client → ALB (WAF) → ECS service `<name>` → <RDS/DynamoDB/S3> → <third parties>

## Trust boundaries
1. Internet ↔ ALB
2. ALB ↔ ECS (private subnet)
3. Service ↔ data store
4. Service ↔ external APIs

## Assets
| Asset | Classification | Where stored |
|---|---|---|

## Threats (STRIDE)
| # | Category | Threat | Likelihood (L/M/H) | Impact (L/M/H) | Mitigation | Covered by (Story/AC or control) |
|---|---|---|---|---|---|---|
| T1 | Spoofing | … | | | | |
| T2 | Tampering | … | | | | |
| T3 | Repudiation | … | | | | |
| T4 | Information disclosure | … | | | | |
| T5 | Denial of service | … | | | | |
| T6 | Elevation of privilege | … | | | | |

## Missing security requirements
- <Mitigation without an AC → to requirements-author>

## Residual risk
<Accepted risks, who accepted, date.>

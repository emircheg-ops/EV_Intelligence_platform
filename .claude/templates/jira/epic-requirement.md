<!-- Jira: Epic | labels: req | Summary: <Feature name> -->

## Problem
<What problem, for whom, and why now. 2–4 sentences.>

## Goals & success metrics
- G1: <measurable goal, e.g. "90 % of orders cancellable without support contact">
- G2: …

## Out of scope
- …

## Actors & roles
| Actor | Description | Permissions |
|---|---|---|
| <Customer> | … | … |
| <Admin> | … | … |

## Business rules
- BR1: …

## Data
| Entity | Key fields | Classification (public/internal/confidential/restricted) | Personal data? | Retention |
|---|---|---|---|---|

Data residency: <EU only / none>

## Non-functional requirements
| Area | Requirement (with number) |
|---|---|
| Performance | p95 latency ≤ <x> ms at <y> req/s |
| Availability | <99.9 %> monthly; RPO <x>, RTO <y> |
| Security | AuthN: <…>; AuthZ: <…>; TLS 1.2+; encryption at rest (KMS) |
| Audit logging | Events: <login, permission change, data export, …> retained <x> days |
| Observability | /health, /ready, structured logs, metrics: <…> |
| Accessibility | <WCAG 2.2 AA if UI> |

## Dependencies & interfaces
- <External API / service>: contract, failure behaviour.

## Compliance relevance
SOC 2: <e.g. CC6.1, CC7.2> · ISO 27001: <e.g. A.5.15, A.8.15, A.8.26>

## Open questions
- [ ] Q1: … (owner, due)

## Stories
<Created as child issues; list keys here after creation.>

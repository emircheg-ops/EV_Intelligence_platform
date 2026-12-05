<!-- Jira: Story | parent: <Epic> | labels: req | Summary: <verb + object, e.g. "Cancel an unshipped order"> -->

**As a** <actor>, **I want** <capability>, **so that** <benefit>.

## Acceptance criteria
**AC1 – <happy path name>**
- Given <context>
- When <action>
- Then <observable outcome, with exact values/status codes>

**AC2 – <negative / validation path>**
- Given …
- When …
- Then …

**AC3 – <authorization path>**
- Given a user without <permission>
- When …
- Then the request is rejected with 403 and an audit event `<event>` is written

## Applicable NFRs
- <latency / audit logging / retention / accessibility items from the Epic that apply here>

## Notes
- Assumptions, UI references.
- GraphQL operations affected (query / mutation / subscription names, key input and output fields), if the Story touches the API.

## Definition of Done
- [ ] All ACs covered by automated tests tagged with this key
- [ ] Code reviewed and merged; CI + security scans green
- [ ] Deployed to staging and QA passed
- [ ] Released to production

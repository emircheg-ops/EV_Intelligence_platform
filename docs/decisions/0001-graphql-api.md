# ADR 0001 — GraphQL for the client-facing API

- **Status:** Accepted
- **Date:** 2026-12-05
- **Jira:** SCRUM-33
- **Decided by:** product owner

## Context

The EV Intelligence Platform needs an API for submitting research requests, answering clarification questions, editing scenario assumptions, rerunning comparisons, inspecting evidence and approving reports. Research jobs are long-running and clients need progress updates. Results are nested (scenario → vehicles → specifications → evidence → sources), and different screens need different slices of that graph. The project description (§9, §11) already proposes GraphQL.

## Decision

The client-facing API is **GraphQL only**, served at `/graphql`, implemented with **Strawberry** (code-first) mounted in **FastAPI**. The only non-GraphQL HTTP endpoints are `/health` and `/ready` for load-balancer and orchestration probes.

GraphQL is the client interface only. It is not the internal transport between the product's research agents or between backend services.

Conventions (single `input` per mutation, idempotency keys, cursor pagination, typed error unions, depth/complexity limits, introspection off outside dev, subscriptions for job progress) are defined in `CLAUDE.md` → "API conventions (GraphQL)".

## Consequences

- Clients fetch exactly the nested data a screen needs in one round trip; the evidence/provenance graph maps naturally onto the schema.
- Long-running research uses async job mutations plus a `researchJobUpdated` subscription (with polling as fallback).
- Extra security work is required: query depth/complexity/alias limits, field-level authorization, CSRF protection (no GET queries), disabled introspection in staging/prod. These are covered by the developer, QA and security agents.
- HTTP caching is less useful than with REST; caching happens at the service/data layer instead.
- N+1 query risk is handled with DataLoaders.
- The schema (`schema.graphql`) is a reviewed artifact in every PR that changes it.

## Alternatives considered

- **REST (OpenAPI):** simpler caching and tooling, but many endpoints or over-fetching for nested comparison and evidence views.
- **REST + GraphQL:** two APIs to secure, version and test; no requirement justifies both.

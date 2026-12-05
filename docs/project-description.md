> Reference copy of the original project description (Version 1.0, December 2026).
> The source of truth for requirements is Jira Epic SCRUM-33 and its Stories.

**EV INTELLIGENCE PLATFORM**

Multi-agent research, comparison and decision-support system for electric vehicles

**FULL PROJECT DESCRIPTION & IMPLEMENTATION BLUEPRINT**

*Version 1.0 \| December 2026*

# Document purpose

This document defines the EV Intelligence Platform as an advanced agentic-AI learning and portfolio project. It describes the product vision, target users, scope, agent responsibilities, workflows, architecture, data model, GraphQL interface, AWS deployment approach, safety controls, evaluation strategy, development backlog and acceptance criteria.

The specification is intentionally technology-aware but not tied to a single data provider. Data sources, licensing, regional availability and API terms must be validated before implementation. The initial product is a research and decision-support tool; it does not buy vehicles, negotiate with dealers or make financial decisions on behalf of users.

# Executive summary

The EV Intelligence Platform is a multi-agent application that researches electric vehicles, collects and normalizes technical and commercial information, compares vehicles against user-defined requirements, estimates ownership costs, identifies uncertainty and produces evidence-backed recommendations.

A user can ask a natural-language question such as: “Find the best electric sedan available in Europe for under €60,000, considering real-world range, charging performance, warranty, battery characteristics and five-year total cost of ownership.” The platform converts the request into a structured research plan, delegates work to specialist agents, checks conflicting evidence, calculates comparable metrics and returns a ranked shortlist with transparent assumptions and source references.

The project is designed to develop practical skills in multi-agent orchestration, tool use, structured outputs, parallel research, data provenance, agent debate, human approval, evaluation and production-oriented reliability.

# 1. Product vision and objectives

## 1.1 Vision

Help people make better-informed EV purchase and ownership decisions by turning fragmented vehicle data and market information into a consistent, explainable comparison.

## 1.2 Primary objectives

- Research and compare EVs across multiple manufacturers and markets.

- Normalize specifications so that competing vehicles can be compared on a like-for-like basis.

- Estimate total cost of ownership (TCO) using explicit, editable assumptions.

- Evaluate charging suitability, range, warranty and reliability evidence.

- Expose missing, stale or contradictory information instead of silently guessing.

- Produce recommendations that explain trade-offs and cite supporting sources.

- Demonstrate meaningful multi-agent collaboration rather than a collection of unrelated chatbots.

## 1.3 Success principles

- Evidence before confidence: every material claim should be traceable to a source or calculation.

- Comparable before ranked: normalize units, trims, model years, markets and test cycles before scoring.

- Transparent assumptions: distinguish sourced facts, estimates, user inputs and agent interpretations.

- Human control: users approve consequential actions and can inspect or override assumptions.

- Graceful uncertainty: if evidence is weak or unavailable, say so and reduce confidence.

# 2. Users and key use cases

| **User type** | **Need** | **Example task** |
| --- | --- | --- |
| EV buyer | Shortlist vehicles matching budget and use case | Compare family EVs under €55,000 in Poland. |
| Current EV owner | Understand charging, efficiency and ownership trade-offs | Compare winter highway range and home-charging options. |
| Automotive researcher | Monitor market changes and new models | Identify new European electric sedans announced this quarter. |
| Fleet / company analyst | Compare fleet economics | Estimate five-year TCO for 20 vehicles. |
| EV enthusiast | Explore technical specifications | Compare battery chemistry, charging curves and drivetrain configurations. |

## 2.1 Core user journeys

1.  Natural-language comparison: user describes budget, geography, body style, range, charging and other preferences.

2.  Vehicle deep dive: user selects a model and receives a sourced technical and ownership profile.

3.  Market watch: user saves criteria and receives a report when relevant models, prices or specifications change.

4.  Scenario analysis: user changes annual mileage, electricity prices, charging mix, insurance, financing or ownership period and recalculates TCO.

5.  Evidence review: user opens each important claim to inspect source, retrieval date, market, model year and confidence.

# 3. Scope and phased delivery

## 3.1 MVP scope

- One initial geography: choose a specific launch market (recommended: Poland, with European model coverage where data is available).

- A curated dataset of at least 20 EV models, with clearly identified model year, trim and market.

- Natural-language request intake and conversion into a validated comparison brief.

- Parallel research by specialist agents using approved data sources and tools.

- Normalized vehicle specifications and source provenance.

- Configurable TCO calculator with explicit assumptions.

- Multi-criteria comparison and explainable ranking.

- Debate / review step to identify weaknesses, contradictions and missing data.

- Human review of the final report before export or sharing.

## 3.2 Out of scope for the first release

- Automated vehicle purchasing, dealer negotiation or financial transactions.

- Guaranteed predictions of depreciation, reliability or future resale prices.

- Unverified scraping that violates website terms or data-provider licensing.

- Real-time telemetry from a user's vehicle or direct vehicle control.

- Personalized financial, tax or legal advice.

- Automatic publishing of market recommendations without a reviewable evidence trail.

## 3.3 Later enhancements

- More countries, currencies, tax regimes and local incentives.

- Charging-network coverage and route-aware charging analysis.

- User profiles, saved garages and household/fleet scenarios.

- Price history, alerts and market-change detection.

- Dealer inventory and availability integrations where permitted.

- User-submitted real-world consumption and charging observations.

- Mobile-friendly dashboard and scheduled research reports.

# 4. Functional requirements

| **ID** | **Requirement** | **Priority** |
| --- | --- | --- |
| FR-01 | Accept a natural-language EV research request. | Must |
| FR-02 | Extract and validate budget, geography, vehicle type and preferences. | Must |
| FR-03 | Ask a clarifying question when a required constraint is ambiguous. | Must |
| FR-04 | Search an approved set of data sources and internal vehicle records. | Must |
| FR-05 | Store each fact with source, retrieval timestamp and applicability context. | Must |
| FR-06 | Normalize units, currencies, model years, trims and test-cycle labels. | Must |
| FR-07 | Calculate TCO from explicit user-editable assumptions. | Must |
| FR-08 | Rank vehicles using a visible scoring model and user priorities. | Must |
| FR-09 | Identify conflicting claims, missing fields and stale data. | Must |
| FR-10 | Generate a comparison report with citations and caveats. | Must |
| FR-11 | Allow users to save, rerun and modify comparison scenarios. | Should |
| FR-12 | Track changes in selected models and prices. | Could |

# 5. Agent architecture and responsibilities

Use a supervisor-led workflow. The supervisor owns the research objective, creates a task plan, delegates bounded tasks to specialist agents, validates returned artifacts and decides whether additional research or human clarification is required. Specialists should return typed, structured results rather than long conversational summaries.

| **Agent** | **Responsibilities** | **Output** |
| --- | --- | --- |
| Research Supervisor | Parse the request, identify missing constraints, plan work, delegate, reconcile outputs and manage final report. | Comparison brief, task plan, final synthesis |
| Market Research Agent | Find candidate models and market-specific availability, price indications and model-year context. | Candidate list with source evidence |
| Specification Analyst | Collect technical specifications and normalize units, trim and test-cycle differences. | Normalized specification records |
| Charging Specialist | Assess AC/DC charging, connector, peak power, charging curve evidence and practical charging fit. | Charging profile and caveats |
| Financial Analyst | Calculate TCO from user assumptions: energy, servicing, insurance, taxes, financing and depreciation scenarios. | Cost breakdown and scenario analysis |
| Reliability & Warranty Analyst | Collect warranty terms, recalls, reliability evidence and known limitations; distinguish evidence quality. | Reliability/warranty assessment |
| Debate / Critic Agent | Challenge ranking, identify unsupported claims, inspect conflicts and propose further checks. | Critique, unresolved questions and confidence adjustments |
| Recommendation Agent | Apply the approved scoring model and produce a balanced, personalized shortlist. | Ranked shortlist with trade-offs and explanation |

## 5.1 Agent design rules

- Give every agent a narrow purpose, explicit input schema, output schema and tool allowlist.

- Agents must distinguish sourced facts from estimates, assumptions and opinions.

- Agents must return “unknown” or “not found” rather than inventing a missing value.

- Do not let the critic rewrite source evidence; it can flag claims for re-checking.

- The supervisor controls task state and completion; specialists do not independently declare the whole workflow complete.

- Limit retries, tool calls, runtime and token budgets per task.

- Persist task inputs, outputs, status and provenance so the workflow can resume after interruption.

# 6. End-to-end workflow

**Request intake —** User submits a comparison request. The API validates basic input and creates a research job.

**Clarification —** Supervisor extracts constraints and asks the user one or more targeted questions if important details are missing.

**Planning —** Supervisor creates a task graph: candidate discovery, specifications, charging, cost, reliability and review.

**Parallel research —** Independent agents research candidate vehicles and return structured evidence bundles.

**Normalization —** Application services normalize units, currencies, trims, model years, test cycles and regional differences.

**Calculation —** Deterministic Python services calculate TCO and weighted scores. LLM agents may explain results but must not be the source of arithmetic truth.

**Critique and reconciliation —** Critic checks unsupported claims, contradictions, gaps and sensitivity to assumptions. Supervisor may dispatch targeted follow-up research.

**Recommendation —** Recommendation agent generates a shortlist and explains why each candidate ranks as it does.

**Human review —** User inspects sources, assumptions, caveats and ranking. User may edit assumptions and rerun.

**Report and persistence —** The system saves the scenario and generates a shareable report with an audit trail.

# 7. Data sources and evidence strategy

The application should use a controlled source registry. Select sources based on availability, permitted use, quality, coverage and cost. Do not assume a website or API permits automated extraction.

| **Data category** | **Potential source types** | **Important controls** |
| --- | --- | --- |
| Official specifications | Manufacturer product pages, brochures, technical documents | Market, trim, model year, retrieval date |
| Prices and availability | Manufacturer configurators, dealer feeds, licensed marketplaces | Currency, VAT, incentives, region, stock vs list price |
| Charging | Manufacturer documentation, independent charging tests, approved datasets | Peak vs sustained power, battery temperature, test conditions |
| Efficiency and range | Official WLTP/EPA figures, independent road tests, owner datasets | Never mix test cycles without clear labeling |
| Warranty and recalls | Manufacturer warranty documents, official recall databases | Country-specific terms and effective dates |
| Reliability | Independent surveys, repair datasets, owner reports | Sample size, methodology and bias warnings |
| Energy and operating costs | User-provided tariffs, official tariff data, public datasets | Date, taxes, time-of-use assumptions |

## 7.1 Evidence record

Every important extracted fact should be stored as a structured evidence item with at least: entity/model identifier, field name, value, unit, market, model year, trim, source title, source URL or provider ID, retrieval timestamp, publication/effective date where available, extraction method, confidence/evidence quality and notes.

## 7.2 Source quality model

- Tier 1: official manufacturer or government documentation.

- Tier 2: reputable independent testing organizations and established automotive publications.

- Tier 3: licensed marketplaces, structured industry datasets and transparent owner surveys.

- Tier 4: forums, social posts and anecdotal reports; useful as leads, not as sole support for important claims.

Confidence must not be treated as a magical LLM-generated number. Define an explainable rubric based on source authority, recency, directness, consistency and completeness.

# 8. Core calculations and ranking

## 8.1 Total cost of ownership

Calculate TCO using deterministic code. The exact model can evolve, but the MVP should clearly show the components and assumptions.

Illustrative formula:

**TCO = purchase cost + financing cost + energy + servicing + insurance + taxes + other costs − estimated resale value**

- Purchase cost: transaction price after separately stated incentives and fees.

- Financing: interest and fees based on user-supplied loan assumptions; do not double-count principal repayment.

- Energy: annual distance × consumption per distance × effective electricity cost, adjusted for charging mix and losses.

- Servicing and tyres: explicit annual or per-distance assumptions.

- Insurance and taxes: market- and user-specific inputs; show unknown values rather than inventing them.

- Resale value: scenario estimate with low/base/high cases, not a guaranteed forecast.

## 8.2 Scoring model

Allow users to adjust weights. A starting model could include purchase price, real-world range evidence, charging capability, five-year TCO, warranty and reliability evidence. The score should be calculated in application code and displayed with its component contributions.

| **Dimension** | **Illustrative default weight** | **Scoring considerations** |
| --- | --- | --- |
| Five-year TCO | 25% | Lower modeled ownership cost scores better; show assumptions. |
| Range suitability | 20% | Fit to user driving pattern; identify test-cycle differences. |
| Charging capability | 20% | Charging curve and practical charging time, not peak kW alone. |
| Warranty | 10% | Vehicle and battery coverage, duration, distance and exclusions. |
| Reliability evidence | 15% | Evidence quality and observed issues; avoid overclaiming. |
| Purchase price / fit | 10% | Budget fit, availability and required vehicle characteristics. |

Weights are illustrative and must be configurable. Avoid false precision: a score such as 83.7/100 should not imply scientific certainty if underlying evidence is incomplete.

# 9. Proposed technical architecture

The architecture separates user-facing API, workflow orchestration, agent execution, deterministic domain services, data storage and external integrations. GraphQL is the client-facing interface; it is not required to be the internal agent-to-agent transport.

| **Layer** | **Suggested technology** | **Role** |
| --- | --- | --- |
| Client | Web UI of choice | Research requests, comparison results, scenario editing and evidence inspection. |
| API | Python + FastAPI + GraphQL library | Authentication, queries, mutations, subscriptions/status. |
| Workflow | Python orchestration service; durable workflow engine if needed | Task graph, retries, checkpoints, cancellation and resumption. |
| Agent runtime | Claude Agent SDK | Specialist agent sessions, tool use and structured task execution. |
| Domain services | Python modules | Normalization, scoring, currency conversion and TCO calculations. |
| Relational storage | PostgreSQL | Users, vehicles, specifications, evidence, scenarios and jobs. |
| Vector retrieval | pgvector or managed vector service | Semantic retrieval over source documents where useful. |
| Object storage | Amazon S3 | Original documents, reports and raw ingestion artifacts. |
| Async messaging | Amazon SQS / EventBridge | Background jobs and event-driven processing where appropriate. |
| Compute | Amazon ECS Fargate | Containerized API and worker services; choose Lambda only for suitable short tasks. |
| Secrets and identity | AWS Secrets Manager + IAM | Credentials, least-privilege service access and role separation. |
| Observability | CloudWatch + OpenTelemetry | Logs, traces, metrics, alarms and cost monitoring. |

## 9.1 Logical components

- GraphQL API: creates jobs, retrieves job status, returns comparison results and accepts user feedback.

- Research orchestrator: owns workflow state and delegates tasks to specialist agents.

- Agent worker: executes a bounded agent task with an explicit tool policy and output contract.

- Source adapters: isolate provider-specific APIs and extraction logic.

- Vehicle catalog: canonical records for make, model, model year, trim and market.

- Evidence store: records claims and their sources.

- Calculation service: deterministic TCO and scoring calculations.

- Report service: creates HTML/PDF/JSON reports.

- Evaluation harness: runs fixed test cases and scores output quality.

# 10. Suggested data model

| **Entity** | **Key fields / purpose** |
| --- | --- |
| VehicleModel | id, make, model, body_style, generation |
| VehicleVariant | id, model_id, model_year, trim, market, drivetrain |
| Specification | variant_id, field, value, unit, test_cycle, validity dates |
| EvidenceItem | entity reference, claim, source, retrieved_at, quality, confidence notes |
| Source | provider, URL/provider key, source type, terms metadata, last checked |
| ResearchJob | id, user_id, request, status, created_at, completed_at |
| AgentTask | job_id, agent_type, input, output, status, attempts, timestamps |
| ComparisonScenario | constraints, geography, currency, mileage, ownership period, weights |
| ScenarioVehicle | scenario_id, variant_id, computed metrics, score breakdown |
| TCOAssumption | energy price, charging mix, annual mileage, insurance, financing, depreciation case |
| Report | scenario_id, generated artifact, version, created_at |
| ApprovalRecord | job_id, action, approver, decision, timestamp, rationale |

# 11. GraphQL API concept

Illustrative schema only. Exact types should be refined during implementation.

```graphql
type Query {
vehicle(id: ID!): Vehicle
searchVehicles(filter: VehicleFilter!): [Vehicle!]!
researchJob(id: ID!): ResearchJob
comparisonScenario(id: ID!): ComparisonScenario
}

type Mutation {
createResearchJob(input: ResearchRequestInput!): ResearchJob!
answerClarification(input: ClarificationInput!): ResearchJob!
createComparisonScenario(input: ScenarioInput!): ComparisonScenario!
updateScenarioAssumptions(input: ScenarioAssumptionsInput!): ComparisonScenario!
rerunComparison(scenarioId: ID!): ResearchJob!
approveReport(reportId: ID!): Report!
}

type Subscription {
researchJobUpdated(jobId: ID!): ResearchJobEvent!
}
```

## 11.1 API design considerations

- Use asynchronous job creation for long-running research; return a job ID immediately.

- Expose job state and progress without leaking internal chain-of-thought or private model reasoning.

- Return concise explanations, evidence references, calculations and decisions—not hidden reasoning traces.

- Support idempotency keys for job creation and scenario reruns.

- Enforce authorization at resolver and service layers.

- Paginate vehicle search and evidence lists; validate filter complexity.

- Use subscriptions or polling for progress updates depending on deployment needs.

# 12. Human-in-the-loop and governance

The MVP is primarily a read-and-recommend system. Human approval is required for externally visible or consequential operations, including publishing reports to shared spaces, changing saved monitoring rules, or triggering paid third-party actions.

- Show the user the comparison criteria, scoring weights and assumptions before final ranking.

- Allow the user to reject, edit or rerun a recommendation.

- Require approval before any action that incurs material cost or changes external systems.

- Record who approved an action, what was approved, and when.

- Do not allow agents to alter source records without a validated ingestion process.

- Provide a clear way to report incorrect data.

# 13. Security, privacy and operational controls

- Use least-privilege IAM roles for each service and environment.

- Store API keys and provider credentials in AWS Secrets Manager; never commit secrets.

- Treat retrieved web pages, documents and tool outputs as untrusted input. Defend against prompt injection.

- Allowlist tools and domains; validate tool arguments and enforce timeouts and rate limits.

- Separate user data by tenant/user and enforce access checks on every request.

- Encrypt data in transit and at rest; define retention and deletion policies.

- Avoid collecting personal data that is not needed for the comparison.

- Redact credentials, personal information and sensitive tool output from logs.

- Set per-job limits for model calls, tokens, elapsed time, retries and external API spend.

- Use sandboxed execution for any code or document processing that is not fully trusted.

# 14. Evaluation and quality strategy

Evaluation must test the complete system, not just whether an agent produces plausible prose. Create a fixed benchmark of representative research requests and expected facts, calculations and caveats.

| **Evaluation area** | **Example metric / test** |
| --- | --- |
| Factual accuracy | Percentage of material claims supported by valid evidence. |
| Source quality | Share of critical claims supported by authoritative or clearly qualified sources. |
| Freshness | Age of price and availability evidence against configured freshness limits. |
| Normalization | Correct handling of units, model years, trims and WLTP/EPA distinctions. |
| Calculation correctness | TCO results match deterministic reference calculations within tolerance. |
| Ranking stability | Small irrelevant wording changes do not cause large unexplained ranking changes. |
| Uncertainty handling | System flags missing/conflicting data rather than fabricating values. |
| Agent efficiency | Task completion time, model calls, token use and cost per completed report. |
| Reliability | Workflow completion rate, retry success and recovery after worker interruption. |
| User usefulness | Human reviewer rating of clarity, relevance and decision usefulness. |

## 14.1 Required test scenarios

- A vehicle has a WLTP range but no reliable real-world range data.

- Two sources report different DC peak charging powers for different trims or model years.

- A price is listed in a different currency or excludes local taxes.

- A model is not officially available in the user's selected market.

- The user gives an impossible or conflicting set of requirements.

- A source is stale or no longer accessible.

- One specialist agent times out while other agents complete successfully.

- The critic identifies a claim with no supporting evidence.

- The user changes annual mileage and electricity price; TCO and ranking are recalculated.

- The system must return a useful result even when some optional research sources fail.

# 15. Definition of Done for the MVP

- A user can submit a natural-language EV comparison request.

- The system can ask for clarification when key constraints are missing.

- At least 20 curated EV variants are available with traceable provenance.

- At least five specialist agents contribute to a research run.

- Vehicle facts are normalized with market, trim, model-year and unit context.

- The TCO calculator passes deterministic unit tests.

- The ranking model exposes weights and component scores.

- The critic detects seeded contradictions and unsupported claims in evaluation cases.

- The final report includes source references, assumptions, missing data and caveats.

- A user can edit assumptions and rerun a comparison.

- Workflow state survives worker restart or recoverable failure.

- Logs, traces, cost metrics and error states are available.

- The application is deployed to a non-production AWS environment with documented setup instructions.

# 16. Suggested implementation sprints

| **Sprint** | **Main work** | **Exit outcome** |
| --- | --- | --- |
| Sprint 0 — Product and data foundation | Finalize launch market, user stories, source policy, canonical vehicle/variant model, sample dataset and benchmark requests. | Approved scope, schema, source registry and sample data. |
| Sprint 1 — Working vertical slice | Build GraphQL request intake, job persistence, one research agent, one source adapter and a basic report. | One end-to-end comparison works with traceable evidence. |
| Sprint 2 — Specialist agents | Add market, specification, charging, finance and warranty/reliability agents with typed contracts. | Parallel specialist research returns validated structured outputs. |
| Sprint 3 — Normalization and calculations | Implement canonical units, trim/model-year handling, TCO engine and configurable scoring. | Reproducible calculations and comparable vehicle records. |
| Sprint 4 — Critique and recommendation | Add critic, targeted re-research, ranking explanation and final report generation. | Contradictions and unsupported claims are surfaced. |
| Sprint 5 — UX, governance and reliability | Add scenario editing, approval records, retries, checkpoints, rate limits and evaluation dashboard. | Reviewable and recoverable MVP. |
| Sprint 6 — AWS deployment and hardening | Containerize, deploy, configure IAM/secrets/monitoring, run load and failure tests, document operations. | Portfolio-ready deployed release. |

# 17. Suggested repository structure

```
ev-intelligence-platform/
├── README.md
├── pyproject.toml
├── .env.example
├── app/
│ ├── api/
│ │ ├── graphql/
│ │ └── auth/
│ ├── orchestration/
│ │ ├── supervisor.py
│ │ ├── workflow.py
│ │ └── state.py
│ ├── agents/
│ │ ├── market_research.py
│ │ ├── specification_analyst.py
│ │ ├── charging_specialist.py
│ │ ├── financial_analyst.py
│ │ ├── reliability_analyst.py
│ │ ├── critic.py
│ │ └── recommender.py
│ ├── tools/
│ │ ├── source_registry.py
│ │ ├── vehicle_search.py
│ │ └── document_retrieval.py
│ ├── domain/
│ │ ├── models.py
│ │ ├── normalization.py
│ │ ├── tco.py
│ │ └── scoring.py
│ ├── data/
│ ├── services/
│ └── config/
├── migrations/
├── tests/
│ ├── unit/
│ ├── integration/
│ ├── evaluation/
│ └── fixtures/
├── infra/
│ ├── docker/
│ └── aws/
└── docs/
├── architecture.md
├── decisions/
└── operations.md
```

# 18. Key risks and mitigations

| **Risk** | **Impact** | **Mitigation** |
| --- | --- | --- |
| Inconsistent vehicle variants | Invalid comparisons | Use canonical model/variant IDs and require market, trim and model year. |
| Stale or incorrect prices | Misleading TCO and rankings | Timestamp all price data; show freshness and allow user overrides. |
| Conflicting technical claims | Reduced trust | Store competing evidence, explain discrepancy and avoid silent selection. |
| LLM hallucinations | False recommendations | Require evidence references; deterministic calculations; critic and benchmark tests. |
| Source terms / access restrictions | Legal or operational exposure | Use official/authorized APIs and review provider terms before ingestion. |
| High inference and search costs | Uncontrolled operating costs | Cache, deduplicate, limit research depth and enforce per-job budgets. |
| Agent workflow failures | Incomplete reports | Persist state, use bounded retries, timeouts and resumable tasks. |
| Misleading score precision | False confidence | Expose weights, uncertainty and score components; avoid excessive decimal precision. |

# 19. Portfolio deliverables

- Public GitHub repository with clear setup and architecture documentation.

- Architecture diagram and key architecture decision records (ADRs).

- Documented agent roles, tool permissions and structured input/output contracts.

- Working deployed demo or recorded walkthrough using synthetic or properly licensed data.

- Evaluation dataset and repeatable benchmark results.

- Example reports demonstrating source traceability and transparent assumptions.

- Operational runbook covering deployment, monitoring, costs and failure recovery.

- Security notes describing prompt-injection defenses, IAM boundaries and data handling.

# 20. Open decisions before implementation

The following decisions should be made during Sprint 0 rather than guessed in code:

- Initial launch geography and supported currencies.

- Vehicle categories: sedans only, or all passenger EV body styles.

- Initial source providers and permitted data access methods.

- Whether the first dataset is manually curated, API-fed or a hybrid.

- TCO horizon and default assumptions (annual mileage, energy prices, charging mix, insurance, financing and resale scenarios).

- Whether users need accounts and saved scenarios in the MVP.

- Preferred frontend and authentication provider.

- Expected budget for model inference, search/data APIs and AWS hosting.

# Appendix A — Example user request

> *“Compare electric sedans available in Poland with a purchase budget of €60,000. I drive approximately 20,000 km per year, mostly on highways, and can charge at home. Rank the best options based on realistic highway range, charging performance, five-year total cost of ownership, warranty and reliability. Show the assumptions, identify missing information and explain why the top three vehicles rank where they do.”*

# Appendix B — Example final report structure

1. Executive recommendation and shortlist.

2. User requirements and constraints interpreted by the system.

3. Vehicles included and excluded, with reasons.

4. Comparison table of normalized specifications.

5. Charging analysis and practical range caveats.

6. Five-year TCO breakdown and assumptions.

7. Warranty and reliability evidence summary.

8. Scoring weights, component scores and sensitivity analysis.

9. Debate/critic findings, unresolved conflicts and missing evidence.

10. Source register with links, retrieval dates and applicability notes.

# Closing note

The EV Intelligence Platform should be judged by the quality, traceability and usefulness of its decisions—not by the number of agents. A small set of well-scoped agents, deterministic domain logic, strong evidence handling and robust workflow control will make a more credible portfolio project than a large collection of loosely coordinated agents.

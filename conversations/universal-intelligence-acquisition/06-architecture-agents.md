# 06 — Architecture and Agent Capabilities

**Version:** 0.1  
**Status:** Logical architecture; no production deployment claimed

## 1. Architectural principle

The user-facing interface is a projection of the system, not the runtime. The durable system consists of requirements, policy, collection, evidence, analysis, knowledge, orchestration, permissions, actions and audit. The same workflow must remain usable through chat, web, mobile, voice or an API.

## 2. Logical components

1. **Intake:** receives natural-language questions, voice notes, URLs, files, datasets and scheduled requirements.
2. **Requirement interpreter:** converts the request into an explicit intelligence requirement and flags ambiguity.
3. **Policy and permission gate:** checks scope, source authority, privacy, access, action level and escalation needs.
4. **Orchestrator:** selects the workflow and required capabilities; does not itself make unapproved external changes.
5. **Collection planner:** selects source families, query variants, date windows, indicators and stop conditions.
6. **Source adapters:** web search, official feeds, APIs, repositories, documents, user-authorised connectors and licensed sources.
7. **Processor:** parses, normalises, translates, deduplicates and extracts entities/dates while preserving raw source references.
8. **Evidence and claim registry:** stores traceable evidence and claim assessments.
9. **Analysis engine:** performs comparisons, timelines, trend analysis, contradiction handling and hypothesis testing.
10. **Knowledge repository:** preserves sources, evidence, reports, entities, requirements and historical versions.
11. **Product composer:** produces briefings, research reports, maps, ledgers, datasets or approved structured outputs.
12. **Action router:** converts findings into proposed tasks or actions; enforces permission and approval boundaries.
13. **Audit and evaluation:** records every material step and measures quality.

## 3. Reusable capability catalogue

Use modular skills rather than one giant prompt. A capability should have a narrow purpose, explicit inputs/outputs, dependencies, safety notes, test cases and version history.

- `requirement-intake`: capture and clarify the intelligence question.
- `source-discovery`: discover candidate public/licensed/authorised sources.
- `source-evaluation`: assess source suitability and limitations.
- `evidence-capture`: preserve provenance and locators.
- `claim-verification`: test atomic claims and counterevidence.
- `entity-resolution`: link entities only when evidence supports identity.
- `timeline-analysis`: reconcile event and publication chronology.
- `comparative-analysis`: compare declared options and criteria.
- `trend-monitoring`: detect material change against a baseline.
- `research-synthesis`: integrate evidence into an answer or report.
- `knowledge-curation`: add, link, correct and supersede repository records.
- `action-proposal`: convert findings into reviewable next steps.
- `quality-review`: check citations, uncertainty, recency, coverage and policy.

Skills should be discoverable and loaded on demand. A registry of skill names and descriptions can be lightweight; full instructions and heavier references are retrieved only when needed. This reflects the progressive-disclosure and portability ideas in the Omi agent-skills discussion.

## 4. Agent roles (logical, not mandatory separate models)

| Role | Responsibility | Must not do |
|---|---|---|
| Intake analyst | Define requirement, scope and indicators | Invent missing user intent |
| Collection analyst | Find relevant sources and record provenance | Bypass access restrictions |
| Verification analyst | Assess claims and counterevidence | Treat source prestige as proof |
| Research analyst | Synthesize findings and implications | Conceal uncertainty |
| Knowledge curator | Maintain IDs, links, history and corrections | Rewrite history silently |
| Monitor | Detect material changes | Repeat stale items for volume |
| Action coordinator | Draft actions and approval requests | Execute external side effects without permission |
| Quality reviewer | Check evidence, logic and policy | Rubber-stamp unsupported output |

For the MVP, one model or human can perform several roles through staged workflow steps. Multiple autonomous agents are a later design choice, not an implementation prerequisite.

## 5. Runtime sequence

`INTAKE → MEMORY/CONTEXT → POLICY → ORCHESTRATOR → PLAN → PERMISSION → COLLECT → VALIDATE → ANALYSE → REVIEW → APPROVAL → DELIVER/ACTION → AUDIT → EVALUATE → LEARN`

Memory should supply relevant context, not override current evidence. Retrieved history is a lead and a continuity aid; time-sensitive claims must be reverified.

## 6. Suggested implementation evolution

**Stage 0 — Research notebook:** Markdown + Git, manual source and evidence records, reusable prompts, append-only corrections.

**Stage 1 — Assisted collection:** approved search/API connectors, structured capture templates, duplicate checks and report generation.

**Stage 2 — Scheduled monitoring:** recurring monitors with baselines, indicator rules, change detection and no-update reports.

**Stage 3 — Runtime service:** typed contracts, persistent database, task queue, workflow orchestration, adapter permissions, observability and evaluations.

**Stage 4 — Controlled action:** approval workflows, idempotency, retries, rollback/compensation and action verification.

## 7. Possible LOG_ON implementation mapping

This is a future architecture mapping, not a statement that these components are currently deployed for this workstream:
- TypeScript + Zod for typed request/evidence/output contracts;
- PostgreSQL for relational requirements, sources, claims, reports and actions;
- Redis + BullMQ for durable queued collection and recurring jobs;
- LangGraph or another explicit workflow engine for staged orchestration;
- MCP/tool adapters for external systems, treated as untrusted and permissioned;
- OpenTelemetry + Langfuse or equivalent for traces, cost and evaluation;
- Next.js/React for the interface and evidence views.

Keep workflow/business rules outside free-form prompt text. The runtime must enforce permissions independently of the model.

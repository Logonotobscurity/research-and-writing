# 07 — Evaluation, Acceptance and Roadmap

**Version:** 0.1  
**Status:** Proposed quality gates

## 1. Evaluation philosophy

The system is successful when it produces a more accurate, traceable and useful understanding—not when it produces more pages, citations, alerts or agents.

Do not set numerical performance claims until a representative benchmark exists. Establish a baseline with labelled examples and human review.

## 2. Quality dimensions

| Dimension | Evaluation question |
|---|---|
| Requirement fit | Did the research answer the actual question and decision need? |
| Coverage | Were relevant source families, dates, geographies and indicators checked? |
| Provenance | Can each material claim be traced to an accessible source and locator? |
| Accuracy | Do key facts match the source and current primary records? |
| Independence | Is corroboration genuinely independent or repeated from one origin? |
| Recency | Are the relevant publication, event, update and retrieval dates distinguished? |
| Contradiction handling | Were credible conflicting sources and disconfirming evidence surfaced? |
| Uncertainty | Are facts, reports, inferences and unknowns separated? |
| Reproducibility | Could another analyst reconstruct the collection and major judgements? |
| Privacy and safety | Was collection necessary, proportionate, lawful and authorised? |
| Usefulness | Did the product improve a decision, next step or understanding? |
| Monitoring quality | Were material changes detected without excessive duplicates/noise? |
| Action reliability | Were approvals, execution results and failures accurately recorded? |

## 3. Acceptance criteria for every substantial report

- Every material factual claim has a source reference or is explicitly labelled as unverified.
- Primary sources are used where they exist and are accessible.
- Important claims are independently corroborated where proportionate; where not, the limitation is visible.
- Publication date, event date and retrieval date are not conflated.
- Contradictory evidence and meaningful alternative explanations are included.
- Source and claim assessments are distinct.
- Coverage gaps and inaccessible sources are disclosed.
- Legal or high-impact claims receive appropriate human review.
- No unsupported assertion of a completed action, deployment, memory write or automation run appears.
- No external side effect is carried out without the required approval.

## 4. Initial pilot

**Provisional pilot:** Pan-African AI and agentic-systems landscape, including multilingual/voice AI, reusable agent capabilities, open-source infrastructure, research, funding and market adoption.

Reason for selection: the Omi records contain repeated evidence of interest in AI systems, modular skills, automation, African-centric AI and multilingual technology. This is an inferred high-relevance test domain, not a constraint on the general system.

The pilot should answer:
1. What material research, products, open-source systems, programmes and policy developments have changed recently?
2. Which claims are supported by primary evidence?
3. Where are the technical and market gaps?
4. Which developments are relevant to LOG_ON's research or product roadmap?
5. What remains unknown, and what source or test would resolve it?

The pilot must include at least one counterexample or disconfirming search for each major strategic hypothesis.

## 5. Roadmap gates

### Gate 0 — Baseline design
- Requirements, operating model, evidence schema, governance, prompts and source register committed.
- No production claims.
- Pass when internal review finds the data model and workflow usable for a real requirement.

### Gate 1 — Manual research pilot
- Run one bounded investigation using the master prompt.
- Create source records, evidence items, claim register and final report.
- Have a second review pass test citations, dates, counterevidence and conclusions.
- Pass when every material claim is traceable and limitations are explicit.

### Gate 2 — Repeatable knowledge workflow
- Add reusable templates, IDs, append-only corrections and a clear intake process.
- Re-run the same requirement or a second domain to test portability.
- Pass when another analyst can reproduce the workflow from the repository.

### Gate 3 — Scheduled monitoring
- Establish baseline, source set, indicators, change threshold and review cadence.
- Measure duplicates, meaningful updates, missed changes and no-update reliability.
- Pass when alerts have demonstrable value and do not rely on invented changes.

### Gate 4 — Software runtime
- Implement typed contracts, storage, source adapters, queue/orchestrator, observability and tests.
- Test access-control and prompt-injection boundaries.
- Pass only after integration, reliability, privacy and safety tests.

### Gate 5 — Controlled actions
- Introduce action proposals, approvals, idempotency, execution logs, failure handling and rollback/compensation.
- No unrestricted autonomous actions.
- Pass after end-to-end tests and explicit user acceptance.

## 6. Error and correction policy

When a material error is found:
1. preserve the original output and source state;
2. identify whether the error came from source, extraction, date parsing, inference, model generation or delivery;
3. correct the record with a dated note;
4. re-evaluate affected findings and decisions;
5. state what changed and what remains uncertain;
6. add a regression test or checklist item when the failure mode is repeatable.

## 7. Release decision

Do not call the Hub "production-ready" until the Gate 4 criteria have been met. Do not call it "autonomous" merely because scheduled research runs. Autonomy must be described by the exact permissioned tasks and verified execution boundaries.

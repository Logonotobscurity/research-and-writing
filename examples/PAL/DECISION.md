---
id: EXAMPLE-DECISION-PAL-001
project: PAL
date: 2026-12-05
decision: "Keep transcription fidelity and intent-to-action correctness as separate evaluation dimensions in the proposed PAL evaluation design."
status: proposed
evidence_finding_ids: [EXAMPLE-FIND-PAL-001]
evidence_source_ids: []
alternatives:
  - "Use transcription error as the sole evaluation dimension."
  - "Combine all outcomes into one score before validating component measures."
assumptions:
  - "The evaluation protocol can define and annotate distinct outcome dimensions."
revisit_when: "After inspecting candidate datasets, defining annotation rules, and testing whether the separate measures are reliable and useful."
supersedes: null
superseded_by: null
owner_approval: pending
approved_at: null
---

# Decision Example — Separate Evaluation Dimensions

## What Are We Deciding?

Whether the proposed evaluation design should separate transcription fidelity from intent-to-action correctness.

## Evidence Considered

- Finding: `EXAMPLE-FIND-PAL-001`
- Sources: none attached; this proposal is based on an untested design hypothesis.

## Alternatives Considered

1. Use transcription error as the sole evaluation dimension.
2. Combine all outcomes into one score before validating component measures.
3. Keep the dimensions separate and test their reliability and explanatory value.

## Decision and Rationale

**Proposed only.** The third option is the current recommendation for evaluation design, but it has not been accepted as a project decision.

## What Would Make Us Reconsider?

Evidence that the proposed dimensions cannot be measured reliably, or that an alternative evaluation design better predicts intended system outcomes.

## Consequences and Follow-up

The linked example task remains proposed. It must not enter the live task queue until the owner accepts the decision.

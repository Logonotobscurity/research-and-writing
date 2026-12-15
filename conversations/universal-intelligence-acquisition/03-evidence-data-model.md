# 03 — Evidence and Knowledge Data Model

**Version:** 0.1  
**Status:** Initial Markdown-first data contract

## 1. Design objective

Keep the record small enough to maintain manually, but structured enough to support retrieval, comparison, monitoring, audit and later migration into a database. The repository is the source of truth; a future database or vector index must be rebuildable from durable records.

## 2. Core record types

### Requirement

`REQ-YYYY-NNN`

Fields: id, title, original_request, interpreted_question, purpose, decision_context, scope, exclusions, priority, indicators, collection_constraints, output_type, opened_at, owner, status, stop_rule, review_date.

### Source

`SRC-YYYY-NNN`

Fields: id, title, publisher, author, canonical_url, source_family, source_type, primary_or_secondary, original_publication_date, last_updated_date, accessed_at, access_method, language, geographic_scope, source_reliability_assessment, incentives_or_bias, limitations, archive_reference, file_hash_if_applicable.

### Evidence item

`EVID-YYYY-NNN`

Fields: id, requirement_id, source_id, excerpt_or_observation, locator (page, section, timestamp, line, record ID), observed_at, captured_at, extraction_method, transformation_notes, artifact_reference, artifact_hash_if_applicable, supports_or_challenges, limitations, sensitivity_level.

### Claim

`CLM-YYYY-NNN`

Fields: id, claim_text, claim_type, scope, as_of_date, supporting_evidence_ids, challenging_evidence_ids, source_independence_notes, claim_assessment, confidence, unresolved_questions, reviewer, reviewed_at.

### Finding / analysis

`FIND-YYYY-NNN`

Fields: id, requirement_id, finding, linked_claims, inference_chain_summary, assumptions, alternative_explanations, limitations, confidence, next_test.

### Report

`REP-YYYY-NNN`

Fields: id, requirement_id, title, version, created_at, status, linked_findings, audience, decision_context, source_manifest, coverage_note, review_status.

### Monitor

`MON-YYYY-NNN`

Fields: id, requirement_id, watch_question, baseline_date, indicators, source_set, cadence, last_checked_at, next_check, change_threshold, alert_policy, last_result, enabled, owner.

### Decision / action

`DEC-YYYY-NNN` and `ACT-YYYY-NNN`

Fields: id, linked_report_or_finding, proposed_action, expected_outcome, owner, risk, reversibility, required_approval, approval_record, execution_reference, result, verified_at.

## 3. Claim-type vocabulary

- `verified_fact`
- `reported_claim`
- `inference`
- `hypothesis`
- `disputed`
- `unknown`
- `unsupported`

Do not label an inference as a fact because it is plausible. Attribute reported claims to the reporting source. Keep contradictory evidence visible.

## 4. Two separate assessments

**Source reliability** asks how suitable this source is for this kind of information. Consider:
- authority and competence on the subject;
- proximity to the original event or record;
- direct observation versus repetition;
- methodology and transparency;
- historical accuracy where known;
- incentives, conflicts and potential bias;
- whether the source is current for the question.

**Claim credibility** asks how well this particular claim is supported. Consider:
- directness and specificity of evidence;
- consistency with primary records;
- genuinely independent corroboration;
- contradictory or disconfirming evidence;
- temporal and geographic fit;
- whether the claim is falsifiable and precisely worded.

A respected source can publish a mistaken claim. A lesser-known source can publish a correct primary document. Never collapse source quality and claim confidence into one score.

## 5. Confidence labels

| Label | Use |
|---|---|
| **High** | Multiple strong lines of evidence, normally including primary evidence and independent corroboration where the claim warrants it; important contradictions addressed. |
| **Moderate** | Evidence supports the assessment but is incomplete, not fully independent, or has material limitations. |
| **Low** | Limited, indirect, weak, stale or contested evidence. |
| **Undetermined** | The available evidence cannot support a responsible confidence judgement. |

Confidence is an assessment of the evidence available for a stated claim at a stated time, not a guarantee of truth or a mathematical probability unless a calibrated model is explicitly documented.

## 6. Date model

Keep dates distinct:
- `event_at`: when the event is said to have happened;
- `published_at`: first publication date/time;
- `updated_at`: source's last update where available;
- `accessed_at`: when the collector retrieved it;
- `captured_at`: when an artifact or evidence record was preserved;
- `reported_as_of`: the time period the claim describes.

Store timezone offsets where available. Never silently convert a date-only source into an exact timestamp.

## 7. Example evidence record

```yaml
id: EVID-2026-001
requirement_id: REQ-2026-001
source_id: SRC-2026-001
excerpt_or_observation: "The regulator published a new guidance document."
locator: "Official notice page, heading 'Guidance', paragraph 2"
event_at: null
published_at: "2026-12-10"
accessed_at: "2026-12-15T09:30:00+01:00"
captured_at: "2026-12-15T09:31:00+01:00"
extraction_method: "Manual review of official HTML page"
supports_or_challenges: "supports"
limitations:
  - "The page establishes publication, not the effect of the guidance on a particular business."
sensitivity_level: "public"
```

This is a schema illustration, not a record of a real event.

## 8. Repository layout

```text
intelligence-hub/
  README.md
  00-inbox/
  01-requirements/
  02-collection-plans/
  03-sources/
  04-evidence/
  05-claims-and-findings/
  06-analysis/
  07-reports/
  08-entities-and-maps/
  09-monitoring/
  10-decisions-and-actions/
  11-reviews-and-corrections/
  schemas/
  prompts/
```

The first implementation may hold the workstream specification in this Git repository. Create operational subfolders and individual records as real requirements arise; do not create empty files merely to imitate a future architecture.

## 9. Provenance and preservation

Store the original source link and enough metadata to retrieve it again. Preserve only content the collector is authorised to retain. For evidence likely to be used in a formal investigation or dispute, use a separate higher-assurance process: preserve original artifacts, record acquisition steps, calculate integrity hashes close to collection, protect hash records, and maintain an access/transfer log. NISTIR 8387 discusses these considerations for digital evidence handlers. Routine research does not automatically become forensic evidence because a hash was calculated.

## 10. Corrections and supersession

Never overwrite a material finding without a history. Add a correction note that states:
- the earlier claim or record;
- what was wrong or incomplete;
- the new evidence;
- the corrected assessment;
- date and reviewer;
- whether downstream reports or decisions require revision.

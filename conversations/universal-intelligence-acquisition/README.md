# Universal Intelligence Acquisition — LOG_ON Workstream

**Version:** 0.1 design baseline  
**Prepared:** 2026-12-15  
**Status:** Draft implementation specification on a review branch; not a deployed service  
**Repository:** `Logonotobscurity/research-and-writing`  
**Branch:** `workstream/universal-intelligence-acquisition-v0.1`

## Purpose

Design a reusable, model-independent capability that turns a question, rough idea, document, voice note, URL, or monitoring requirement into a defensible intelligence product and, where authorised, a controlled next action.

The system is broader than TikTok, market scanning, or ordinary web search. It should support general knowledge acquisition across public, licensed, and explicitly authorised sources. OSINT is one collection discipline within the system; it is not the whole product identity.

**Core proposition:** information is input; intelligence is information evaluated and analysed against a defined requirement for a decision or understanding need.

## Current status and boundaries

This workstream records a specification, an operating method and one bounded desk-research pilot with a second-pass verification addendum. It does **not** claim that a production collector, database, agent runtime, source connector, repository synchroniser, or external action service has been deployed.

The existing Git repository is the durable source of truth for this design. The first implementation is intentionally Markdown + Git. No database or autonomous multi-agent runtime is required to validate the method.

Omi was used as a source of prior conversations and durable memory. The Omi connector available in this session exposed retrieval/search operations, but no create/update-memory operation. Therefore, this workstream records Omi source references; it does not claim that Omi memories were changed.

## Navigation

- [01 — Intelligence requirements](01-requirements.md)
- [02 — Operating model and collection lifecycle](02-operating-model.md)
- [03 — Evidence and knowledge data model](03-evidence-data-model.md)
- [04 — Collection and verification protocol](04-collection-verification.md)
- [05 — Governance and assurance](05-governance-assurance.md)
- [06 — Architecture and agent capabilities](06-architecture-agents.md)
- [07 — Evaluation, acceptance and roadmap](07-evaluation-roadmap.md)
- [08 — Universal operating prompt](08-universal-operating-prompt.md)
- [09 — Omi source register](09-omi-source-register.md)
- [10 — Automation baseline and monitoring plan](10-automation-baseline.md)
- [11 — First pilot: Pan-African AI and agentic-systems landscape](11-pilot-2026-12-15-pan-african-ai-landscape.md)
- [12 — Pilot evidence ledger](12-pilot-evidence-ledger.md)
- [13 — Second-pass verification addendum](13-second-pass-verification-addendum.md)

## Operating principles

1. Start with the requirement and the decision it is meant to support—not with a favourite tool.
2. Preserve source provenance, dates, collection method, and known limitations.
3. Separate source reliability from the credibility of a particular claim.
4. Label verified facts, attributed reports, inference, hypotheses, disputed claims, and unknowns distinctly.
5. Seek disconfirming evidence; distinguish genuinely independent corroboration from repeated copies of one source.
6. Treat publication date, event date, update date, and retrieval date as different fields.
7. Do not fill gaps with invented facts, URLs, sources, quotes, results, or claims of tool execution.
8. Prefer lawful, proportionate, purpose-bound collection; publicly accessible does not automatically mean unrestricted use.
9. Default to read-only research. Require explicit permission for external side effects.
10. Keep the system modular and portable. Models and providers can change; the repository and evidence trail must remain durable.

## Evidence categories used in this workstream

| Label | Meaning |
|---|---|
| **Verified** | Directly supported by accessible evidence whose provenance and relevant details have been checked. |
| **Reported** | A source states it; the report is attributed and not necessarily independently established. |
| **Inference** | A reasoned interpretation from identified evidence; assumptions are exposed. |
| **Hypothesis** | A testable explanation or possibility that remains unconfirmed. |
| **Disputed** | Credible evidence conflicts or important sources disagree. |
| **Unknown** | Evidence is absent, inaccessible, incomplete, or insufficient. |
| **Proposal** | A design or action suggested in this specification, not a historical fact or completed implementation. |

## Source basis

### Omi records retrieved on 2026-12-15

The source register identifies Omi conversation IDs, dates, titles, the level of source access, and limits. The most relevant underlying transcripts concern automation and scheduling, Pipedream, multi-agent platform design, modular agent skills, and turning information into structured learning materials. Omi summaries and speech-to-text transcripts are treated as records of what was captured, not as independent verification that every idea was implemented.

### External reference material

1. Defense Intelligence Agency, [Open-Source Intelligence (OSINT)](https://www.dia.mil/About/Open-Source-Intelligence/): describes collection, assessment, and reporting of publicly available information to satisfy defined intelligence requirements, and warns that volume without relevance creates information overload.
2. Office of the Director of National Intelligence, [How the Intelligence Community Works](https://www.intelligence.gov/how-the-ic-works): describes processing as organising/refining collection and analysis as evaluating and integrating information into products.
3. Nigeria Data Protection Commission, [Nigeria Data Protection Act, 2023](https://ndpc.gov.ng/wp-content/uploads/2024/03/Nigeria_Data_Protection_Act_2023.pdf): relevant statutory baseline for processing personal data in applicable circumstances.
4. Nigeria Data Protection Commission, [GAID 2025](https://ndpc.gov.ng/wp-content/uploads/2025/03/NDP-ACT-GAID-2025-MARCH-20TH.pdf): describes the principles under section 24, lawful bases under section 25, and privacy-by-design and related controls.
5. NIST, [NISTIR 8387 — Digital Evidence Preservation: Considerations for Evidence Handlers](https://doi.org/10.6028/NIST.IR.8387): useful for higher-assurance evidence preservation, provenance, hashing, integrity, and chain-of-custody thinking. It is not a blanket requirement to apply forensic procedures to every routine research note.

## Change discipline

This is a draft baseline. Future changes should be made as dated, reviewable commits. Do not silently rewrite a source record, erase a contradiction, or turn an inference into a verified fact. Record material changes, why they were made, and which evidence supports them.

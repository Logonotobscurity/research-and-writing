# Research & Writing

A durable notebook for research, writing, conceptual development, and the evolution of ideas across conversations.

## Editorial principles

- Preserve the development of an idea, not only its final formulation.
- Distinguish **user statements**, **assistant interpretations**, **joint conclusions**, and **open hypotheses**.
- Never present a reconstructed summary as a verbatim transcript.
- Keep uncertainty visible. Separate verified facts, reported claims, inference, hypothesis, assumption, and unknown.
- Record disagreements and revisions rather than silently overwriting earlier positions.
- Use evidence → hypotheses → tests → conclusions when developing research.
- Treat each distinct conversation as a self-contained folder, while allowing account-wide synthesis documents to connect recurring themes.

## Conversation archive

### Research-led systems building and intellectual orientation

`conversations/research-led-systems-builder/`

A focused, phase-by-phase record of the discussion about investigative curiosity, research, complex problem-solving, systems architecture, building, and technology integration. Its central conclusion is that investigation and building are complementary parts of one iterative working pattern.

### Account-wide conversation history and workstreams

`conversations/account-wide-history-and-workstreams/`

A cross-conversation synthesis of the major themes and workstreams discussed across the account: research and collaboration method, Identity-Tension Writing, LOG_ON's business and growth systems, agent architecture and assurance, PAL and African-language voice research, memory and consent products, the product portfolio, product engineering, technical learning, opportunity intelligence, career positioning, creative and communication work, and the latest November 2026 discussion.

This folder includes a phase map, thematic documents, a portfolio register, and an evidence/maintenance protocol. It complements rather than replaces the focused research-led-systems-builder folder.

### Identity escalation, cognitive dissonance, and attention-getting copy

`conversations/identity-escalation-attention-hooks/`

A focused record of the 6–8 November 2026 conversation that researched cognitive dissonance, identity escalation, and self-labeling techniques; generated ready-to-use attention lines and TikTok flyer cards; and iteratively refined the prompt for a daily automation that produces fresh lines. Includes phase documents and a source registry.

### Possibility Field and Search-Space Assurance

`conversations/possibility-field-search-space-assurance/`

A focused record of the 6–8 November 2026 conversation that took verified findings from Swansea University human–AI collaborative design research (Walton et al. 2026 and related diversity studies) and translated them into a runtime primitive (Possibility Field / ExplorationPolicy) and an assurance category (Search-Space Assurance). The thread applied the primitive to the LOG_ON product and operations flowchart architecture, preserving product independence and the existing “Can do ≠ may do” principle while adding “Can generate ≠ should converge” for exploratory tasks. Includes phase documents, source registry, and gap ledger.

### Cultural Bridge Tech: LLM Bias Detection Toolkit

`conversations/cultural-bridge-tech-llm-bias-detection-2026-10-12/`

A focused record of the October 2026 conversation that began from a shared Grok link on a Cultural Bridge LLM bias detection toolkit (SAE feature analysis + Gemma Scope for cross-lingual adversarial robustness). The thread expanded the design into a modular hybrid architecture incorporating MIMO multi-channel inputs and PAL (program-aided) executable analysis, produced full architecture and prompt-flow descriptions, and generated a proposal-ready visual diagram. Includes phase documents and sources.

### Account-wide source archive

[Account-wide Source Archive](conversations/account-wide-source-archive/README.md)

A source-first chronology of recoverable wording, original saved outputs, prompt/version evidence, URL provenance, automation results, Library references, and explicit gaps.

## Archive status

These materials are structured research records, **not complete raw exports of every message**. They are based on the conversation context and project details available at the time of writing. Synthesised passages are labelled as such; exact quotations are used only where exact wording is available. Project states and historical metrics must be reverified before external use.

Future additions should preserve exact source text when available, append new dated phases, and record what changed and why rather than silently rewriting the historical record.


---

## Personal Research OS v0.1

A lightweight operating layer for turning selected conversation notes and captured sources into evidence-linked findings, project decisions, tasks, and weekly learning.

**Source of truth:** this repository. Other apps and AI interfaces are projections, not competing databases.

**v0.1 implementation:** Markdown + Git + AI-assisted drafts. No database, autonomous agents, or automatic external actions.

### Layout

```text
00-inbox/                 Selected captures awaiting triage
01-sources/               Canonical source records
02-findings/              One-claim research findings
03-projects/              One project record per project
04-decisions/             Dated decision records
05-tasks.md               Single canonical task queue
06-reviews/               Dated weekly reviews
templates/                Six reusable Markdown templates
examples/                 Inert examples, not live records
conversations/            Existing conversation archive; preserved
README.md                 Operating specification
```

Git does not track empty directories, so `.gitkeep` files preserve initial folders until their first records are added.

### Record model

The six reusable templates are Note, Source, Finding, Project, Decision, and Weekly Review. Tasks are records in `05-tasks.md`; there is intentionally no separate task template or task database.

Project files link to task IDs but do not copy task details. Each task appears once in the canonical task queue.

### Canonical IDs

| Record | Format | Example |
|---|---|---|
| Note | `NOTE-YYYYMMDD-001` | `NOTE-20261205-001` |
| Source | `SRC-0001` | `SRC-0001` |
| Finding | `FIND-0001` | `FIND-0001` |
| Project | Canonical slug | `PAL`, `VOXFLOW`, `LOG_ON-OS`, `POPPIN-CUP` |
| Decision | `DEC-YYYYMMDD-001` | `DEC-20261205-001` |
| Task | `TASK-YYYYMMDD-001` | `TASK-20261205-001` |
| Weekly review | `REVIEW-YYYYMMDD` | `REVIEW-20261205` |

IDs are permanent and never recycled. Allocate the next unused sequence for the relevant date or record family. `EXAMPLE-` IDs under `examples/` are reserved demonstration IDs and must never be copied into live records.

### Linking and traceability

Use exact IDs in relationship fields and lists; do not substitute titles or informal labels.

```text
NOTE -> SOURCE -> FINDING -> DECISION -> TASK -> REVIEW
```

This is a traceability path, not a requirement that every record have every predecessor:

- A note may be an original observation or question with no source yet.
- A source may be captured before it has been evaluated.
- A **Verified** finding requires inspected source records and precise evidence locations.
- An **Inference** must show its supporting evidence and the reasoning connecting evidence to conclusion.
- A **Hypothesis** may have `sources: []` only when its source-free basis and validation plan are explicit. It remains a hypothesis, not a verified result.
- An **Unknown** may have `sources: []` when it records an information gap and a concrete resolution path.
- A consequential project task must reference an **accepted** decision. A task without a decision is allowed only when explicitly owner-directed or routine operational maintenance, with that basis recorded.
- A weekly review links to the IDs it reviewed and to task IDs created or prioritised.

Use an empty list or `null` where a relationship does not exist. Never invent a link to make the chain appear complete.

### Evidence and source rules

- Capturing a URL, DOI, paper, or repository does not validate it.
- `unverified` means captured but not inspected.
- `checked` means opened and relevant content inspected.
- `corroborated` means a material claim has been checked against independent supporting evidence; record what was independently corroborated.
- `unavailable` means the source could not be accessed or resolved. Record the failure rather than silently substituting another source.
- Record precise locations: page, section, table, figure, dataset split, repository path, commit, or timestamp.
- Preserve publication date and access/retrieval date separately.
- A model-generated summary, search snippet, or note is not a substitute for inspecting the underlying source.
- Keep contrary evidence, scope limits, and uncertainty visible.
- Never fabricate bibliographic metadata, quotations, dataset characteristics, benchmark results, or publication status.

### Daily and weekly rhythm

**Daily — approximately 10 minutes**

1. Review `00-inbox/`.
2. Convert reusable material into a Note, Source, Finding draft, or proposed Task.
3. Add exact links where they exist.
4. Leave unresolved items in the inbox; do not force conclusions.
5. Remove disposable captures only after confirming that no unique evidence or decision rationale would be lost.

**Weekly — approximately 30 minutes**

1. Create a dated record from `templates/weekly-review.md` in `06-reviews/`.
2. Process unreviewed notes and sources.
3. Record what research established, weakened, disproved, or left unknown.
4. Revisit proposed, accepted, superseded, and stale decisions.
5. Update project records and task statuses.
6. Select up to three priority outcomes and represent actionable outcomes as task IDs.
7. Record what is deliberately not being pursued.

### Automation and human authority

**Safe to automate as drafts or read-only assistance:** ID suggestions, metadata extraction, DOI-resolution proposals, duplicate detection, summaries, candidate tags, relationship suggestions, stale-record reports, reminders, and weekly-review compilation.

**Human approval required:** evidence classification, research conclusions, project direction, decision acceptance, task priority, deadlines, and changes to accepted project state.

**Never automatic in v0.1:** publishing, sending external communications, merging code, deleting records, deploying software, or making consequential changes to external systems.

AI output remains a draft until reviewed. A source summary is not evidence by itself. A proposed decision is not accepted until the owner approves it. A proposed task is not an active commitment until its basis and priority are approved.

**Can do ≠ may do.**

### Change control

- Preserve the existing conversation archive and append dated records rather than silently rewriting history.
- Correct records by adding a dated correction or superseding record when historical interpretation changes.
- When a decision changes, create a new decision and populate `supersedes`; do not erase the previous decision.
- Use Git commits for meaningful batches of changes. Review diffs before merging.
- Keep `main` as the trusted record; review OS changes before merging.

### Success checks

The OS is working when these can be answered from repository records in under two minutes:

1. What evidence supports a consequential decision?
2. Which findings changed a project's direction or implementation?
3. What is the next approved task for each active project?

### Initial project seeds

- [PAL](03-projects/PAL.md) — working direction captured from owner context; implementation and evaluation claims still require current verification.
- [POPPIN-CUP](03-projects/POPPIN-CUP.md) — project identity recorded; objective and scope intentionally remain undefined until supplied by the owner.

The examples in `examples/` demonstrate record structure only. They are not approved decisions, empirical results, or active tasks.

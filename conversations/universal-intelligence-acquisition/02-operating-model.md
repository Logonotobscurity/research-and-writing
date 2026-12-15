# 02 — Operating Model and Collection Lifecycle

**Version:** 0.1  
**Status:** Proposed operating procedure

## 1. Intelligence cycle

The operating cycle is:

**Direction → Requirement → Collection plan → Acquisition → Processing → Verification → Analysis → Product → Dissemination → Feedback → Knowledge retention.**

This reflects the distinction in official intelligence-cycle material between collecting information, processing it into an organised form, and analysing it into a product. The cycle is iterative: analysis can expose a gap that sends collection back to the source stage.

## 2. Three operating modes

### A. Investigative research (on demand)

Triggered by a question, idea, URL, transcript, document, dataset, or problem. It produces a bounded investigation with a clear scope, source ledger, claim register, analysis and conclusion.

### B. Continuous intelligence (scheduled)

A requirement is monitored on a recurring schedule. Each run should identify only new or materially changed information, compare against the previous baseline, and state when nothing material changed. It should not repeat stale items to fill a quota.

### C. Event-triggered intelligence

A meaningful indicator—such as a policy announcement, release, funding event, security advisory, product launch or regulatory change—triggers a focused investigation. In the initial implementation, event triggers may be detected by scheduled review or manual intake; no real-time trigger infrastructure is claimed.

## 3. Standard workflow

1. **Capture:** preserve the user’s original request, source material and attachments where available.
2. **Interpret:** identify the actual information need and decision context.
3. **Plan:** define key questions, sub-questions, indicators, search terms, source families, period and stop criteria.
4. **Acquire:** collect from public, licensed or explicitly authorised sources. Record retrieval details at collection time.
5. **Normalise:** parse, classify, deduplicate, extract entities and dates, translate where necessary, and retain the original form alongside derived text.
6. **Verify:** check material claims against primary sources and independent corroboration; test contradictions and source dependence.
7. **Analyse:** compare evidence, timelines, patterns, alternatives, causes and plausible scenarios. Expose assumptions.
8. **Produce:** write the appropriate intelligence product for the user's intended decision or learning need.
9. **Preserve:** store requirements, source records, evidence, analyses, product versions and decisions in the repository.
10. **Monitor:** where requested, watch for changes against a recorded baseline.
11. **Review:** assess accuracy, usefulness, missed signals, corrections and next collection needs.

## 4. Source families

- Official and institutional sources: regulators, agencies, public datasets, legislation, court/public filings, standards bodies, official statements.
- Primary technical sources: product documentation, release notes, source code, issue trackers, standards, security advisories.
- Academic and scientific sources: papers, preprints, conference proceedings, institutional repositories, datasets.
- Corporate and commercial sources: company announcements, filings, investor materials, licensed databases.
- News and professional media: reporting with named authors, sourcing and editorial accountability.
- Social and community sources: public posts, professional communities, forums and creator channels; usually discovery leads unless the author is the primary source for their own statement.
- Geospatial and statistical sources: maps, public geodata, census/economic datasets, imagery and transport/infrastructure data where lawful.
- User-supplied and connected sources: documents, emails, notes, Omi records, repositories and authorised APIs.

## 5. Intelligence product formats

Choose the lightest format that answers the requirement:

- Quick answer with supporting citations.
- Evidence ledger / claim verification.
- Research brief or literature review.
- Market, competitor, technology or ecosystem map.
- Opportunity or career tracker.
- Regulatory or policy brief.
- Technical comparison or architecture review.
- Event timeline or change report.
- Scenario analysis / risk register.
- Monitoring digest.
- Structured dataset or JSON for another approved system.

## 6. Standard report structure

Every substantial product should include:

1. **Question and scope:** the original requirement and any interpretation.
2. **Key judgement:** the direct answer, including a no-conclusion answer where warranted.
3. **Findings:** numbered claims with evidence links.
4. **Evidence assessment:** source type, date, directness, independence and limitations.
5. **Analysis:** what the evidence means; separate facts from inference and hypotheses.
6. **Counterevidence:** relevant contradictions, alternative explanations and missing evidence.
7. **Confidence:** high, moderate, low or undetermined, with a reason.
8. **Implications:** why it matters for the stated decision or learning need.
9. **Recommended next step:** only where supported; distinguish recommendation from action.
10. **Coverage and gaps:** sources searched, time window, inaccessible sources, exclusions, freshness and known blind spots.
11. **Source list:** canonical links, authors/publishers and publication/retrieval dates.

## 7. Analysis discipline

Use techniques appropriate to the problem:
- entity and relationship mapping;
- timeline and event reconstruction;
- comparative analysis against explicit criteria;
- trend and anomaly detection;
- hypothesis generation and disconfirmation;
- causal reasoning with alternative explanations;
- scenario analysis with assumptions;
- research-gap analysis;
- decision matrices and sensitivity analysis.

Do not confuse sequence with causation, association with causation, popularity with truth, or the absence of search results with proof that something does not exist.

## 8. Change monitoring

For each monitor, record a baseline and the indicator list. A change is material only when it affects the requirement—for example, a deadline, price, legal status, product capability, leadership, location, funding status, policy, security status or a previously unknown relationship.

Each update must show:
- what changed;
- the previous and new state where available;
- when the event occurred;
- when the source published or updated it;
- when the system retrieved it;
- why the change is material;
- whether the source is primary or corroborating;
- what action, if any, is warranted.

## 9. No-update reporting

A run that finds no material new information should say so. It should also state what was checked and whether source access was complete. "No update found in the sources checked" is acceptable; "nothing happened" is not unless the evidence supports that broader claim.

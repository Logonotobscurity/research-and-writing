# 01 — Intelligence Requirements

**Version:** 0.1  
**Status:** Proposed requirements baseline

## 1. Mission

Provide a general-purpose capability for acquiring and organising relevant information, evaluating evidence, producing decision-support intelligence, retaining knowledge, monitoring change, and preparing controlled actions.

The system must work across subject areas. A user may ask about a new technology, a business, a policy change, a scientific question, an opportunity, a person in a public professional role, a market, a location, or an unfamiliar subject. The domain changes; the evidence discipline does not.

## 2. Primary users and decision contexts

- Individual researcher or learner.
- LOG_ON analyst, strategist, or product builder.
- SME or business decision-maker.
- Client or partner receiving a defined research deliverable.
- Technical operator maintaining monitoring and collection workflows.

Do not assume every investigation is commercial. The decision may be to learn, compare, validate, plan, monitor, publish, build, investigate a technical problem, or decide not to act.

## 3. Requirement object

Every non-trivial investigation should have a requirement record before broad collection begins.

| Field | Required content |
|---|---|
| Requirement ID | `REQ-YYYY-NNN` |
| Title and status | Short title; proposed, active, blocked, completed, superseded |
| Request as received | Preserve original question or source text where available |
| Interpreted question | Clear, answerable intelligence question |
| Purpose | Why the information is needed |
| Decision or learning need | What understanding or decision this may support |
| Scope | Topic, geography, time window, entities, and source universe |
| Exclusions | What must not be collected or concluded |
| Priority | P1 critical, P2 high, P3 normal, P4 exploratory |
| Indicators | Observable signs that would answer or update the question |
| Collection constraints | Lawful basis/authority, source terms, privacy, budget, access |
| Output | Brief, comparison, evidence ledger, map, watch, report, dataset, etc. |
| Stop rule | Condition for stopping or returning an uncertainty statement |
| Review | Owner, date opened, next review, status and decision |

## 4. Requirement quality test

A requirement is ready for collection when it is:

1. **Specific enough:** the subject and intended question can be identified.
2. **Purpose-bound:** the user can explain what the answer is for.
3. **Scoped:** geography, timeframe, entities, or exclusions are specified where material.
4. **Observable:** there are plausible indicators and source types.
5. **Proportionate:** the collection effort and personal-data exposure are justified by the purpose.
6. **Answerable:** the system can state what evidence would support, weaken, or fail to answer it.

For an open-ended request, the analyst should state sensible working assumptions and begin where possible. Ask only when one missing detail materially changes the investigation or creates an authority/privacy problem.

## 5. General intelligence requirements

These are reusable categories, not a limit on what users can research.

- **Discovery:** What exists? Who provides it? Where can it be found?
- **Status:** What is true now? What changed, and when?
- **Explanation:** What caused or may explain the observed condition?
- **Comparison:** How do the options differ against declared criteria?
- **Forecasting:** What may happen under stated assumptions and scenarios?
- **Verification:** Is a claim supported, contradicted, outdated, or unverified?
- **Opportunity:** What opportunities exist, who is eligible, and what is the deadline?
- **Risk:** What could fail, harm, block, or invalidate the plan?
- **Landscape:** Which entities, technologies, actors, regulations, or relationships matter?
- **Learning:** What is the current state of knowledge, and what should be learned next?
- **Monitoring:** What indicators should be watched for meaningful change?
- **Action support:** What options follow from the evidence, and which require approval?

## 6. Initial domain watchlist

The first operating baseline will prioritise topics already represented in the Omi records and LOG_ON work:

1. AI systems, agentic workflows, agent skills, automation infrastructure and AI assurance.
2. African AI research, multilingual/culturally aware technologies, voice systems and local digital infrastructure.
3. Business, SME, market, product, customer and technology opportunity intelligence.
4. Career, learning, fellowship, grant, accelerator, open-source and builder opportunities.
5. Science, research publications, technical standards and emerging technologies.
6. Policy, regulation, trade, payments, data protection and relevant public-interest developments.
7. Defensive cybersecurity, digital safety and responsible technology.

A new request may introduce any other domain. The list is an initial watchlist, not a restriction.

## 7. Priority and effort

- **P1:** Time-sensitive, high-impact, safety/legal/commercial consequence. Use primary sources, independent corroboration where possible, explicit limits, and human review.
- **P2:** Significant decision support. Use a documented collection plan and source evaluation.
- **P3:** Normal research. Use proportionate coverage and clear confidence labels.
- **P4:** Curiosity or exploration. Explore broadly, but mark tentative material and avoid presenting it as established fact.

## 8. Definition of completion

A requirement is not complete merely because many pages were collected. It is complete when the system has either:
- answered the question with traceable evidence and stated confidence;
- identified what remains unknown and why;
- or recorded that the question cannot be responsibly answered within the available access, time, or authority.

Every completed requirement should include a collection coverage note, evidence references, unresolved issues, and a clear conclusion or no-conclusion statement.

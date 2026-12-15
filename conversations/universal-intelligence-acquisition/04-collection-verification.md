# 04 — Collection and Verification Protocol

**Version:** 0.1  
**Status:** Proposed operational standard

## 1. Collection starts from a plan

Before collection, record the requirement, scope, indicators, date range, source families, search strategy, access constraints, and stop rule. Avoid open-ended harvesting. Search widely enough to cover the question, but not so widely that relevance and auditability collapse.

## 2. Source selection

Prefer the source closest to the claim:
- official record for what an institution formally published or decided;
- original filing for the contents of a filing;
- paper or dataset for the authors' reported research methods and results;
- source code, release note or vendor documentation for stated technical behaviour;
- original public statement for what a person or company said;
- independent reporting for corroboration, context and challenge.

Official sources are primary for their own actions and positions; this does not make every factual statement they contain independently established. Independent media are valuable but do not replace primary evidence where a primary record exists.

Social/community sources can expose emerging signals, user experience or leads. Treat them as attributed reports until corroborated. Reposts, syndications and articles citing the same press release do not constitute multiple independent sources.

## 3. Collection record

For each source, preserve:
- canonical URL and title;
- publisher/author;
- source family and whether primary or secondary;
- publication date, update date and retrieval timestamp;
- relevant page/section/timecode/record locator;
- collection method and transformation performed;
- access restrictions or licensing terms;
- language and translation method, if applicable;
- source limitations and any known incentive or conflict;
- artifact reference and hash if preservation needs justify it.

Do not store entire copyrighted works or restricted datasets when a citation, excerpt, metadata record or licensed copy is sufficient.

## 4. Verification sequence

1. Break the requested answer into atomic, checkable claims.
2. Locate the nearest primary evidence for each material claim.
3. Confirm names, identifiers, units, geography, scope and date.
4. Distinguish event date from publication date and retrieval date.
5. Seek independent corroboration where the claim is consequential.
6. Search deliberately for disconfirming evidence and credible alternative explanations.
7. Check whether sources are independent or merely repeat the same original report.
8. Compare current and historical versions where change matters.
9. Record what could not be accessed or independently verified.
10. Assign a claim status and confidence with a short evidence-based explanation.

## 5. Date and recency checks

For current or changing subjects, state the "as of" date. For news, laws, product capabilities, prices, office holders, deadlines and schedules, verify the latest relevant primary source. When reporting an event, compare:
- when it happened;
- when it was first reported;
- when the source was updated;
- when the research was performed.

Do not call an old report the latest development simply because it appeared in a current search result.

## 6. Contradiction handling

When sources disagree:
- preserve each source's claim and date;
- examine whether they refer to different periods, jurisdictions, populations or definitions;
- assess whether one is a correction or superseded version;
- identify dependence between reports;
- explain which interpretation is better supported and why;
- leave the claim disputed if the conflict cannot be resolved.

Do not average incompatible claims or silently choose the convenient source.

## 7. Search strategy

Use a staged search:
- establish terminology, synonyms, translations, acronyms and entity identifiers;
- search official and primary sources;
- search independent specialist sources;
- search community/social sources for discovery and dissenting observations;
- search for contrary claims, corrections, archived versions and known limitations;
- stop when the requirement is answered to its required confidence level or when further collection has low expected value.

Record major query families and source coverage, not necessarily every trivial query string.

## 8. Quality checks by source type

- **Research papers:** verify title, authors, venue, publication status, date, DOI/identifier, methods, sample, limitations and whether results are peer-reviewed or preprint.
- **Company/product claims:** prefer documentation, official release notes, filings, terms and actual product tests; distinguish announced capability from independently tested capability.
- **Opportunity listings:** verify organizer, application page, eligibility, deadline, timezone, fee, funding and current open/closed status on the official page.
- **Regulation:** verify official legal text, commencement, amendments, jurisdiction, effective date and regulator guidance. A news summary is not a substitute for the operative legal source.
- **Security:** prioritize vendor advisories, CVE records and recognised incident sources; distinguish confirmed exploitation from proof-of-concept or speculation.
- **Social media:** verify original account/context, timestamp and original media where relevant; avoid treating engagement or virality as truth.
- **Statistics:** inspect definition, denominator, collection period, geography, sampling, missingness and revision history.
- **Visual material:** establish origin, date and context; use reverse search and metadata only where appropriate and lawful. Do not infer sensitive traits from appearance.

## 9. Stop conditions

Stop collection or escalate when:
- requested collection requires unauthorised access, evasion, stolen credentials or circumvention;
- the work would expose private or sensitive personal data without a valid, proportionate basis;
- there is material risk of harm, targeting, harassment or doxxing;
- the sources are too weak to support the requested certainty;
- a critical source is unavailable and the claim cannot be safely inferred;
- the research question exceeds the agreed purpose or scope.

## 10. Output rule

Every substantial answer should show evidence for its important claims. If the evidence is insufficient, say exactly what was checked, what is missing, and what conclusion cannot yet be drawn.

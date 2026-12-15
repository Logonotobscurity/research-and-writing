# 10 — Automation Baseline and Monitoring Plan

**Verified workspace snapshot:** 2026-12-15  
**Purpose:** Prevent duplicate monitoring and distinguish saved tasks from active execution.

## 1. Existing saved automations observed

The connected automation dashboard returned four saved automations.

| Automation ID | Title | Observed state | Notes |
|---|---|---|---|
| `6af08507061c81919883ba5504143262` | Monthly archive integrity check | Enabled | Existing monthly review of the identity-escalation archive. Next run was reported as 2027-01-08 11:00 Africa/Lagos. |
| `6aa00cae4a7c8191bc57ca542d1ca564` | Daily Opportunity Scanner | Disabled | Broad grants, jobs, fellowships, AI, developer, Africa and expansion signal coverage. |
| `6aa00d5b86ac819195b803bb1fb2a729` | Daily Opportunity Briefing | Disabled | Broad daily developments across AI, Africa, business, policy, research and opportunities. |
| `6aabc4900f94819193ea1bf7d650f379` | Pan-African Expansion Watch | Disabled | Market-entry and expansion signal monitor for African markets. |

These states were read from the dashboard at the snapshot time. They may change later. The three disabled automations were not reactivated or modified during this work.

## 2. Duplication decision

Do not create a second daily opportunities scanner or Pan-African expansion scanner until the user explicitly chooses to resume or replace the existing saved tasks. Their disabled state may be intentional.

The new system should centralise requirements and evidence standards across future scanners, even when individual monitors are implemented separately.

## 3. New proposed monitor

**Title:** Weekly Intelligence Review  
**Cadence:** Weekly, flexible morning delivery, Africa/Lagos timezone.  
**Purpose:** A broad, cross-domain review of newly published or materially changed information that may affect the user's research, projects, business, learning or decisions.

The monitor should:
- inspect the current watchlist and active requirements, not assume the same topics are permanently relevant;
- cover technology/AI/agents, African AI and multilingual systems, business/market developments, research/science, policy/regulation/trade/payments, defensive cybersecurity, and high-value career/research opportunities;
- accept and incorporate any new topic the user adds through the research intake;
- use official/primary sources first and independent corroboration where appropriate;
- distinguish event date, publication date, source update date and retrieval date;
- report 3–8 high-signal findings only when available; fewer is acceptable;
- show source links and an evidence/uncertainty note for every material claim;
- compare each run with prior findings and avoid duplicate stories;
- state when no material update was found in the sources checked;
- never invent findings, URLs, deadlines, scores or execution results;
- avoid collecting unnecessary personal data;
- remain read-only; do not contact, publish, submit, purchase or change external records.

The automation may produce a structured Markdown report. It may write to the GitHub repository only when the relevant connection and file-write capability are available in that run; if the write is not confirmed, it must provide the report in the run output and say it was not committed.

## 4. Activation policy

Only the new weekly cross-domain monitor is intended for creation as part of this baseline. The old disabled daily tasks remain untouched. If the new monitor produces excessive noise or overlaps existing monitors later reactivated by the user, revise or pause it instead of creating more scanners.

## 5. Verification policy

After creation, record the returned automation ID, exact title, schedule, timezone, enabled state and next run. Do not report success unless the automation tool returns a success result. After the first run, evaluate source quality, duplicate rate, relevance, date accuracy, evidence traceability, usefulness and false positives before increasing frequency.

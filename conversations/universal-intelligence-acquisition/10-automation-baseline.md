# 10 — Automation Baseline and Monitoring Plan

**Verified workspace snapshot:** 2026-12-15  
**Purpose:** Prevent duplicate monitoring and distinguish saved tasks from active execution.

## 1. Existing saved automations observed

The connected automation dashboard returned four saved automations before the new task was created.

| Automation ID | Title | Observed state | Notes |
|---|---|---|---|
| `6af08507061c81919883ba5504143262` | Monthly archive integrity check | Enabled | Existing monthly review of the identity-escalation archive. Next run was reported as 2027-01-08 11:00 Africa/Lagos. |
| `6aa00cae4a7c8191bc57ca542d1ca564` | Daily Opportunity Scanner | Disabled | Broad grants, jobs, fellowships, AI, developer, Africa and expansion signal coverage. |
| `6aa00d5b86ac819195b803bb1fb2a729` | Daily Opportunity Briefing | Disabled | Broad daily developments across AI, Africa, business, policy, research and opportunities. |
| `6aabc4900f94819193ea1bf7d650f379` | Pan-African Expansion Watch | Disabled | Market-entry and expansion signal monitor for African markets. |
| `6b215d4c02808191b1ebb27f5313f4b4` | Weekly Intelligence Review | **Enabled** | New cross-domain monitor created on 2026-12-15. Flexible weekly schedule, Monday morning at approximately 08:00 Africa/Lagos; first scheduled run 2026-12-21 08:00 Africa/Lagos. |

The states above are a snapshot from the automation tool and may change later. The three pre-existing disabled automations were not reactivated or modified.

## 2. Duplication decision

Do not create a second daily opportunities scanner or Pan-African expansion scanner until the user explicitly chooses to resume or replace the existing saved tasks. Their disabled state may be intentional.

The new weekly monitor centralises evidence standards and provides a broader cross-domain review; it does not replace the detailed collection plans contained in specialised monitors.

## 3. Weekly Intelligence Review — saved task

**Title:** Weekly Intelligence Review  
**Status:** Enabled; creation confirmed by the automation service.  
**Timezone:** Africa/Lagos  
**Schedule:** `RRULE:FREQ=WEEKLY;BYDAY=MO` with `DTSTART;TZID=Africa/Lagos:20261221T080000`  
**Timing mode:** Flexible; 08:00 is an approximate target, not an exact-time guarantee.  
**Purpose:** Broad, cross-domain review of newly published or materially changed information that may affect the user's research, projects, business, learning or decisions.

The saved instructions require:
- use of current watchlist and active requirements, while allowing new research subjects;
- coverage of AI/agents, African AI and multilingual systems, markets and business, science/research, policy/regulation/trade/payments, defensive cybersecurity, and high-value opportunities;
- primary sources first and independent corroboration where appropriate;
- separation of event date, publication date, source update date and retrieval date;
- 3–8 high-signal findings only when warranted;
- source links and evidence/uncertainty notes for material claims;
- deduplication and explicit no-update reporting;
- lawful source use and data minimisation;
- read-only operation, with no external side effects.

The task's creation and enabled state were confirmed. No first run has occurred yet. The scheduled task is not evidence that a report has already been produced or that findings have been committed to GitHub or Omi.

## 4. Activation policy

Only the new weekly cross-domain monitor was created as part of this baseline. The old disabled daily tasks remain untouched. If the weekly monitor produces excessive noise or overlaps specialised monitors that are later reactivated, revise or pause it instead of creating more scanners.

## 5. Verification policy

After the first run, evaluate source quality, duplicate rate, relevance, date accuracy, evidence traceability, usefulness and false positives before increasing frequency. Do not claim the task has written to GitHub or Omi unless an available write operation is confirmed.

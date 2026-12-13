# Task Queue

This is the **single canonical task register**. A task appears here once only. Project pages and weekly reviews may link to task IDs but must not duplicate task details.

No live tasks have been added by the v0.1 setup. Demonstration tasks are stored under `examples/` and are not active commitments.

## Proposed

Tasks awaiting owner approval or a decision. Do not execute them as commitments.

## Next

Approved tasks ready to begin.

## In Progress

Tasks currently being worked on.

## Blocked

Tasks that cannot proceed. Add the blocker and the condition for resuming.

## Deferred

Tasks intentionally postponed. Record the reason and a review condition.

## Done

Completed tasks. Preserve the completion date and evidence of completion.

## Cancelled

Tasks intentionally stopped. Record who approved cancellation and why.

---

## Task record format

Copy this block into the appropriate status section and replace every placeholder. Keep the task in one section only; move the block when its status changes.

```markdown
### TASK-YYYYMMDD-001 — Action-oriented title

- project: PAL
- decision: DEC-YYYYMMDD-001
- authorization_basis: accepted_decision
- owner_approved: true
- status: next
- priority: medium
- due: null
- created_at: YYYY-MM-DD
- updated_at: YYYY-MM-DD
- done_when: Observable completion condition
- related_note_ids: []
- related_finding_ids: []
- blocked_by: null
- completion_evidence: null
```

### Authorization rules

- For consequential project work, `decision` must contain the ID of an **accepted** Decision.
- A task without a Decision is allowed only when `authorization_basis` is `owner_directive` or `routine_operational`, and the reason is explicit. Set `owner_approved: true` when approval is required.
- A task based on a proposed Decision stays in **Proposed** and must not be treated as an active commitment.
- A task needs an observable `done_when` condition.
- Use `null` or an empty ID list when a relationship does not exist. Never invent a Decision ID.

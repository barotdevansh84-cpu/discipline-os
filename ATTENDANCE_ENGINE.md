# Discipline OS Attendance Engine

## Core Rule

Attendance is never manually marked by the user.

A user is `PRESENT` for a day only when every mandatory task for that day is `VERIFIED`.

Optional tasks do not affect attendance.

## Task State Machine

Allowed task states:

- `NOT_STARTED`
- `IN_PROGRESS`
- `EVIDENCE_REQUIRED`
- `UNDER_REVIEW`
- `VERIFIED`
- `REJECTED`

## State Definitions

### NOT_STARTED

The task exists, but the user has not begun it.

### IN_PROGRESS

The task is actively being worked on or has recorded activity.

### EVIDENCE_REQUIRED

The task requires evidence before verification can happen.

### UNDER_REVIEW

Evidence has been submitted and is awaiting AI or manual review.

### VERIFIED

Evidence has been accepted. Mandatory tasks in this state count toward attendance.

### REJECTED

Submitted evidence was rejected with a reason. The user may resubmit evidence if rules and deadlines allow.

## Allowed Transitions

```mermaid
stateDiagram-v2
  [*] --> NOT_STARTED
  NOT_STARTED --> IN_PROGRESS
  NOT_STARTED --> EVIDENCE_REQUIRED
  IN_PROGRESS --> EVIDENCE_REQUIRED
  EVIDENCE_REQUIRED --> UNDER_REVIEW
  UNDER_REVIEW --> VERIFIED
  UNDER_REVIEW --> REJECTED
  REJECTED --> UNDER_REVIEW
  REJECTED --> IN_PROGRESS
  VERIFIED --> [*]
```

Restricted transitions:

- Users cannot set `VERIFIED` directly.
- Users cannot set attendance directly.
- Rejected evidence must include a reason.
- Reverification of a `VERIFIED` task requires an audit reason and privileged server path.

## Attendance States

Recommended attendance statuses:

- `PENDING`: day still open or verification incomplete.
- `PRESENT`: all mandatory tasks verified.
- `ABSENT`: one or more mandatory tasks missed deadline or final verification window.
- `EXCUSED`: reserved policy/admin state, not normal user UI.
- `LOCKED`: historical state locked from routine recalculation.

## Attendance Derivation

For each user and attendance date:

1. Load all tasks where `task_date` equals the date.
2. Filter mandatory tasks.
3. If mandatory task count is zero, apply Minimum Viable Day rules.
4. If all mandatory tasks are `VERIFIED`, attendance is `PRESENT`.
5. If any mandatory task is not `VERIFIED` after its deadline and grace policy, attendance is `ABSENT`.
6. Otherwise attendance is `PENDING`.

Attendance calculation stores:

- Mandatory task count.
- Verified mandatory count.
- Status.
- Absent reason if absent.
- Computation time.
- Finalization time and idempotency key when the day is finalized.

## Finalization and Race Conditions

Attendance finalization must be transactional per user and attendance date.

Required rules:

- Use a single server-side service or database function to finalize a user-day.
- Acquire a row lock on `attendance_days` or an advisory lock keyed by user id and attendance date before computing final status.
- Re-read mandatory tasks and latest evidence decisions inside the same transaction.
- Use an idempotency key for scheduled cutoff jobs so retries cannot duplicate side effects.
- Apply forest growth and streak updates only after attendance finalization succeeds.
- Late evidence review must use submission time, review status, and grace policy rather than simply overwriting a finalized day.
- Historical status changes after finalization require an audited privileged correction path.

## Deadlines

Each mandatory task may have a deadline.

Deadline rules:

- A task must be `VERIFIED` by its deadline unless a documented grace window applies.
- `UNDER_REVIEW` at deadline may remain pending during review grace.
- `REJECTED` before deadline allows resubmission.
- `REJECTED` after deadline becomes absent unless a policy-defined review correction applies.

Day-level deadline:

- A daily attendance cutoff should exist per user timezone.
- Default should be end of local day unless configured otherwise.
- Store the user's timezone, local attendance date, and exact UTC cutoff timestamp at day generation time.
- Daylight saving transitions and later profile timezone changes must not silently rewrite historical deadlines.

## Review Grace

A review grace window prevents users from being penalized because evidence review is delayed.

Example:

- Evidence submitted before deadline.
- Task is `UNDER_REVIEW` at deadline.
- Attendance remains `PENDING` until review completes.
- If approved, task becomes `VERIFIED` and may count as on-time.
- If rejected, the task becomes `REJECTED`; resubmission rules determine whether attendance can still be recovered.

## Resubmission

Rejected evidence:

- Must include a rejection reason.
- May be resubmitted.
- Creates a new evidence submission record.
- Preserves previous rejected evidence for audit unless deleted under privacy rules.
- Supersedes any prior active submission for the same task requirement through a server-side transition.

Resubmission after deadline:

- Allowed only if policy permits correction of evidence submitted before deadline.
- Must not become a loophole for doing the task late unless the product explicitly supports late recovery.

## Evidence Reuse and Duplicate Evidence

Evidence reuse is not automatically trusted.

Rules:

- The same content hash submitted for a different mandatory task must route to manual review.
- One evidence submission may satisfy only its linked task requirement unless a server-side policy explicitly allows reuse.
- Generic screenshots or photographs must not verify unrelated tasks.
- Only one active `PENDING` or `NEEDS_MANUAL_REVIEW` submission should exist for a task requirement at a time.
- Superseded submissions remain auditable.

## Minimum Viable Day Rules

The Minimum Viable Day prevents empty or poorly configured days from falsely producing attendance.

Rules:

- A day with zero mandatory tasks must not automatically become `PRESENT`.
- The system should require at least one configured mandatory anchor or an explicit scheduled rest day.
- Rest days should be represented by policy, not by user-clicked attendance.
- If no mandatory tasks exist and no rest-day policy applies, attendance remains `PENDING` or becomes `ABSENT` after cutoff, with an internal diagnostic reason such as `NO_MANDATORY_TASKS_CONFIGURED`.

Recommended user-facing statuses:

- `PENDING`: today's plan needs setup.
- `ABSENT`: no valid mandatory work was completed by cutoff.

Avoid exposing internal configuration errors as motivational copy.

## Failure States

Failure conditions:

- Mandatory task deadline passed with state not `VERIFIED`.
- Evidence rejected after final allowable resubmission.
- Evidence missing.
- Evidence deleted before verification.
- Task was improperly configured and no valid requirement existed.

Failure handling:

- Store absent reason.
- Preserve audit events.
- Show recovery suggestions.
- Do not shame the user.

## Edge Cases

### Task Created Late

If a mandatory task is created after the normal deadline, the system must decide whether it belongs to today or a future day. Default: do not allow retroactive mandatory tasks to create or repair attendance without privileged audit.

### Timezone Changes

Attendance dates should be computed in the user's active timezone at the time of day generation. Timezone changes should not silently rewrite historical attendance.

The system should store `timezone_at_generation` and `attendance_cutoff_at` for generated tasks and attendance days. Future days may use the new timezone after a profile change; historical days require audited correction.

### Evidence Submitted Before Deadline, Reviewed After Deadline

Keep attendance `PENDING` during review grace. Final decision should use submission time and review outcome.

### Evidence Deleted

If evidence is deleted before verification, the task returns to `EVIDENCE_REQUIRED` or becomes failed if deadline has passed.

### Optional Task Verified

Optional task verification may affect analytics and forest visuals but never attendance.

### Mandatory Task Removed

Removing a mandatory task after generation can create an attendance bypass. It must be restricted after the task enters progress, evidence, review, rejected, verified, or deadline-proximity states.

Mandatory tasks removed before work starts should leave an audit event. Mandatory tasks removed after cutoff or review activity require privileged correction and must trigger attendance recalculation.

### AI Unavailable

If AI verification is unavailable, evidence should route to manual review or remain pending. It must not be auto-approved.

### Conflicting Evidence

Conflicting evidence should route to manual review.

## Bypass Prevention

The normal user interface must not include:

- Manual attendance present button.
- Direct verified task toggle.
- Client-side evidence approval.
- Deleting mandatory tasks to repair attendance.
- Changing mandatory tasks to optional after failure.
- Moving deadlines after failure without audit.

Server and database protections:

- RLS prevents cross-user edits.
- Verification fields are server-controlled.
- Attendance fields are read-only to normal users.
- State transitions are audited.
- Deadline and mandatory changes after cutoff require privileged audited paths.

## Recalculation Triggers

Recalculate attendance when:

- Mandatory task is created.
- Mandatory task state changes.
- Evidence is approved or rejected.
- Deadline passes.
- Task mandatory flag changes through approved policy.
- User timezone changes for future days.

Historical recalculation should be controlled and audited.

## Streak and Forest Derivation

Streaks and forest growth must be deterministic.

Rules:

- Streaks count finalized attendance days, not client-visible optimistic state.
- Forest growth events must have unique source keys so recalculation cannot create duplicate trees.
- Optional verified tasks may contribute to category visuals only through separate non-attendance rules.
- Late evidence approval after a review grace window must update streaks and forest through the same audited recalculation path as attendance.

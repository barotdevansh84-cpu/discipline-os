# Discipline OS Pre-Implementation Audit

## Scope

Reviewed:

- `AGENTS.md`
- `PRODUCT_SPEC.md`
- `ARCHITECTURE.md`
- `DATABASE_SCHEMA.md`
- `AI_SYSTEM.md`
- `ATTENDANCE_ENGINE.md`
- `DESIGN_SYSTEM.md`
- `DEVELOPMENT_PHASES.md`

No application code was modified. No dependencies were installed. Phase 1 was not started.

## Summary

Recommendation: **GO for Phase 1**, with the documentation corrections in this audit applied before implementation.

Phase 1 is authentication and data foundation only. The confirmed issues mostly affect later phases, but RLS, ownership, migration ordering, and server-only trust boundaries must be kept in mind from the first migration.

## Issues

### 1. Verification Controls Were Scheduled After Attendance MVP

- Severity: HIGH
- Affected system: Development phases, attendance, evidence verification
- Problem: `DEVELOPMENT_PHASES.md` placed Attendance Engine MVP before controlled verification workflows. A strict attendance engine depends on a trustworthy way to move mandatory tasks to `VERIFIED`.
- Exploit or failure scenario: Phase 4 could be implemented with a temporary direct verification path, accidentally creating a manual completion or attendance bypass that later phases have to unwind.
- Recommended correction: Move Manual Review and Verification Controls before Attendance Engine MVP, or explicitly make attendance MVP depend on a server-only verification service. The docs have been corrected by reordering the phases.

### 2. Missing Tables for Planned Productivity Lab Experiments

- Severity: MEDIUM
- Affected system: Database, Productivity Lab, analytics
- Problem: The product spec includes focus and schedule experiments, but the schema only mentioned optional experiment tables.
- Exploit or failure scenario: Experiments may be stored in unstructured analytics blobs, making it difficult to distinguish deterministic observations from AI interpretations.
- Recommended correction: Add `productivity_experiments` and `productivity_experiment_observations` tables.

### 3. Missing Tables for Knowledge Checks and Project Progress Logs

- Severity: MEDIUM
- Affected system: Database, skills, projects, evidence
- Problem: Knowledge checks and project progress records are first-class evidence types, but no dedicated tables were defined.
- Exploit or failure scenario: These evidence types could become ambiguous JSON payloads, weakening verification and analytics.
- Recommended correction: Add `knowledge_checks`, `knowledge_check_attempts`, and `project_progress_logs`.

### 4. Rest Day and Minimum Viable Day Policy Was Underspecified

- Severity: HIGH
- Affected system: Attendance, database
- Problem: Minimum Viable Day rules mention scheduled rest days, but no durable policy table existed.
- Exploit or failure scenario: A user could create empty days or remove mandatory work and later claim the day should count as rest.
- Recommended correction: Add an `attendance_day_policies` table with policy type, date, reason, source, and audit metadata. Rest days must be generated or policy-driven, not user-clicked attendance.

### 5. Attendance Finalization Race Conditions

- Severity: HIGH
- Affected system: Attendance engine
- Problem: The attendance docs did not fully specify transaction boundaries when evidence review, deadline cutoff, and task edits happen concurrently.
- Exploit or failure scenario: A task could be approved at the same time a deadline worker marks the day absent, producing inconsistent attendance or a stale forest/streak update.
- Recommended correction: Use per-user-day transactional finalization, row locks or advisory locks, idempotency keys, and monotonic recalculation rules.

### 6. Evidence Reuse Across Tasks

- Severity: HIGH
- Affected system: Evidence, attendance
- Problem: The docs did not explicitly prevent the same screenshot, photograph, or structured payload from satisfying multiple mandatory tasks.
- Exploit or failure scenario: One generic screenshot could be uploaded repeatedly to verify unrelated mandatory tasks and unlock attendance.
- Recommended correction: Store content hashes, detect duplicate hashes per user, require explicit reuse approval, and never auto-verify duplicate evidence for a different task.

### 7. Duplicate Submission During Review

- Severity: MEDIUM
- Affected system: Evidence, task state machine
- Problem: The docs did not limit multiple active pending submissions for the same requirement.
- Exploit or failure scenario: A user submits many variants before review, causing inconsistent final decisions or excessive AI review cost.
- Recommended correction: Allow only one active `PENDING` or `NEEDS_MANUAL_REVIEW` submission per task requirement unless a prior submission is rejected, withdrawn, or superseded through a server-side transition.

### 8. RLS Update Policy Too Broad as a Default Example

- Severity: HIGH
- Affected system: Supabase RLS, tasks, evidence, attendance
- Problem: The generic RLS update example allowed users to update own rows. For sensitive tables, ownership alone is insufficient.
- Exploit or failure scenario: If copied directly to `tasks`, users may change `state`, `is_mandatory`, `deadline_at`, or verification fields to repair attendance.
- Recommended correction: Use restricted update policies, server-side RPCs, or service-layer transitions for sensitive fields. The docs now warn that default policies are not valid for sensitive state tables.

### 9. Private Evidence URL Exposure

- Severity: HIGH
- Affected system: Evidence storage, privacy
- Problem: Signed URL controls existed but did not specify TTL, refetch behavior, or no persistence.
- Exploit or failure scenario: Long-lived URLs could leak through browser history, logs, screenshots, or shared links.
- Recommended correction: Use short TTLs, ownership checks on every URL mint, no signed URL persistence in database, no URL logging, and no embedding in AI metadata.

### 10. Timer Manipulation

- Severity: MEDIUM
- Affected system: Focus system, evidence
- Problem: Focus logs were described as tamper-aware, but not enough detail was present.
- Exploit or failure scenario: Client-side timers can be paused, resumed, forged, or submitted with exaggerated actual duration.
- Recommended correction: Compute actual duration from server-recorded events, use append-only focus events, reject impossible event sequences, and treat focus logs as evidence of recorded session time rather than quality.

### 11. Timezone and Deadline Edge Cases

- Severity: HIGH
- Affected system: Attendance, recurring tasks
- Problem: The docs mention timezone changes but not DST, local-day generation, or immutable historical timezone snapshots.
- Exploit or failure scenario: A timezone change near midnight or DST transition could move deadlines and incorrectly repair or fail attendance.
- Recommended correction: Store `timezone_at_generation`, local date, cutoff timestamp, and deadline timestamps. Historical attendance must not be silently rewritten by profile timezone changes.

### 12. Streak and Forest Calculation Ambiguity

- Severity: MEDIUM
- Affected system: Forest, analytics
- Problem: Forest trees were defined, but streaks and forest growth events were not explicitly modeled.
- Exploit or failure scenario: Recalculations could create duplicate trees, incorrect growth, or stale streaks after late evidence review.
- Recommended correction: Add deterministic forest/streak derivation rules, unique source constraints, and optional `streak_counters` plus `forest_growth_events`.

### 13. Excessive Gemini API Usage

- Severity: MEDIUM
- Affected system: AI, cost, privacy
- Problem: The AI docs did not define throttling, caching, context budgets, or deterministic fallbacks.
- Exploit or failure scenario: Every task edit or evidence submission could trigger large prompts, wasting tokens and increasing private data exposure.
- Recommended correction: Add AI budget rules, deduplication by input hash, rate limits, smaller context windows, and deterministic first-pass checks.

### 14. Deterministic Features Risk Being Over-AI-Powered

- Severity: MEDIUM
- Affected system: AI, attendance, analytics
- Problem: Several systems mention AI recommendations, but some outputs should be deterministic.
- Exploit or failure scenario: AI could categorize attendance, streaks, deadline misses, or basic analytics inconsistently.
- Recommended correction: Attendance, deadlines, task state transitions, streaks, forest source records, basic analytics, and RLS decisions must be deterministic. AI may explain or recommend, not decide these facts.

### 15. Single-User-First Complexity Risk

- Severity: LOW
- Affected system: Architecture, phases
- Problem: The architecture includes many eventual systems. For single-user-first delivery, implementing all abstractions too early would slow progress.
- Exploit or failure scenario: Phase 1 and Phase 2 could overbuild admin/reviewer infrastructure before core private use works.
- Recommended correction: Keep interfaces narrow, phase migrations sequentially, and implement review/admin surfaces only when the phase requires them.

### 16. Evidence Deletion Could Break Audit or Attendance

- Severity: MEDIUM
- Affected system: Evidence, privacy, attendance
- Problem: Evidence deletion is required for privacy, but deletion before or after verification affects auditability and derived attendance.
- Exploit or failure scenario: A user could delete rejected or suspicious evidence to remove negative context, or deletion of verified evidence could leave unexplained attendance.
- Recommended correction: Use tombstones, retain minimal metadata and decision records, delete private objects when required, and define whether verified attendance remains valid after evidence deletion.

### 17. AI Verification Confidence Alone Is Insufficient

- Severity: HIGH
- Affected system: AI evidence verification
- Problem: Confidence thresholds alone can create false certainty.
- Exploit or failure scenario: A high-confidence hallucinated approval verifies unclear evidence.
- Recommended correction: Require deterministic prechecks, evidence-type policy checks, observed signal requirements, duplicate checks, and manual review for sensitive or ambiguous categories even with high model confidence.

## GO / NO-GO Recommendation

**GO for Phase 1** after these documentation corrections.

Reason:

- Phase 1 is limited to authentication, profiles, Supabase clients, initial RLS, and migration foundation.
- No unresolved issue blocks Phase 1 if the first migration treats RLS narrowly and avoids premature task, evidence, attendance, or AI behavior.
- Phase 2 and later should not begin until the corrected phase order and schema additions are followed.

# Discipline OS Development Phases

## Phase 0: Repository Foundation

Goal:

Establish the approved stack, repository structure, environment conventions, and documentation baseline.

Scope:

- Next.js TypeScript project setup.
- Tailwind CSS and shadcn/ui setup.
- Supabase client structure.
- Environment variable documentation.
- Docker development skeleton.

Features:

- No product features yet.
- Basic app shell only if explicitly requested in this phase.

Files likely affected:

- `package.json`
- `next.config.*`
- `tsconfig.json`
- `tailwind.config.*`
- `app/`
- `components/`
- `lib/`
- `.env.example`
- `docker-compose.yml`
- `Dockerfile`

Database requirements:

- None beyond local Supabase planning.

Testing requirements:

- Type checking.
- Linting.
- Build only when implementation exists.

Completion criteria:

- Approved stack is installed and configured.
- Environment variables are documented.
- No secrets committed.

Explicit out-of-scope items:

- Authentication flows.
- Task engine.
- Attendance.
- AI.
- Evidence upload.

## Phase 1: Authentication and Data Foundation

Goal:

Implement Supabase Auth, profile creation, and database migration foundation.

Scope:

- Sign in and sign out.
- Protected routes.
- User profiles.
- Supabase server and browser clients.
- Initial RLS patterns.

Features:

- Authenticated app access.
- Profile metadata.

Files likely affected:

- `app/`
- `lib/supabase/`
- `middleware.ts`
- `supabase/migrations/`
- `.env.example`

Database requirements:

- `profiles` table.
- RLS policies.
- Profile creation trigger.

Testing requirements:

- Type checking.
- Linting.
- Auth route tests where practical.
- RLS policy smoke tests.

Completion criteria:

- User can authenticate.
- User profile exists.
- User cannot access another user's profile.

Explicit out-of-scope items:

- Tasks.
- Evidence.
- Attendance.
- AI.

## Phase 2: Core Task System

Goal:

Implement task creation, listing, categorization fields, mandatory flags, deadlines, and state transitions excluding verification.

Scope:

- Task CRUD within safe rules.
- Mandatory versus optional tasks.
- Task states through `EVIDENCE_REQUIRED`.
- Basic daily command center data model.

Features:

- Create tasks.
- View today's tasks.
- Start tasks.
- Set evidence requirement manually from allowed types.

Files likely affected:

- `app/`
- `components/tasks/`
- `lib/tasks/`
- `lib/validation/`
- `supabase/migrations/`

Database requirements:

- `tasks`.
- `evidence_requirements`.
- `task_state_events`.
- RLS policies and same-owner checks.

Testing requirements:

- Type checking.
- Linting.
- Task service tests.
- RLS tests for task ownership.

Completion criteria:

- User can manage own tasks.
- Task states are audited.
- No direct verified state control exists.

Explicit out-of-scope items:

- Evidence uploads.
- AI verification.
- Attendance derivation.
- Analytics.

## Phase 3: Evidence Submission

Goal:

Implement private evidence upload and evidence records.

Scope:

- Supabase Storage private bucket.
- Signed upload flow.
- Evidence submission records.
- Task transition to `UNDER_REVIEW`.
- Evidence deletion rules.

Features:

- Upload screenshot or photograph evidence.
- Submit written explanation.
- Link focus log or structured evidence where available.
- View own evidence status.

Files likely affected:

- `app/`
- `components/evidence/`
- `lib/evidence/`
- `lib/storage/`
- `supabase/migrations/`

Database requirements:

- `evidence_submissions`.
- Storage bucket policies.
- RLS restrictions for verification fields.

Testing requirements:

- Type checking.
- Linting.
- Evidence service tests.
- Private storage access tests.
- RLS tests.

Completion criteria:

- Evidence is private.
- User cannot approve evidence.
- Task enters review after submission.

Explicit out-of-scope items:

- AI verification.
- Manual review UI.
- Attendance present calculation.

## Phase 4: Manual Review and Verification Controls

Goal:

Add controlled verification workflows for evidence review.

Scope:

- Review decision service.
- Approve, reject, and manual review paths.
- Rejection reasons.
- Resubmission support.
- Audit records.
- Duplicate and evidence-reuse checks.

Features:

- Evidence approval through server-controlled logic.
- Rejection reason display.
- Resubmission flow.
- One active review submission per task requirement.
- Duplicate content detection.

Files likely affected:

- `lib/evidence/`
- `components/evidence/`
- `app/`
- `supabase/migrations/`

Database requirements:

- Review metadata on evidence.
- Reviewer policy or server-only review path.
- Audit events.
- Duplicate evidence hash indexes.

Testing requirements:

- Type checking.
- Linting.
- Verification transition tests.
- Resubmission tests.
- Duplicate submission tests.
- Evidence reuse tests.

Completion criteria:

- Rejected evidence requires reason.
- Resubmission creates a new record.
- Users cannot self-approve through normal UI or RLS.
- Duplicate evidence cannot silently verify unrelated mandatory tasks.

Explicit out-of-scope items:

- Gemini integration.
- Attendance derivation.
- Advanced developer review console unless explicitly requested.

## Phase 5: Attendance Engine MVP

Goal:

Implement strict attendance derivation from verified mandatory tasks.

Scope:

- Attendance records.
- Server-side recalculation.
- Deadline handling.
- Minimum Viable Day rules.
- Bypass prevention for task deletion and mandatory flag changes.
- Per-user-day transactional finalization.

Features:

- Derived `PENDING`, `PRESENT`, and `ABSENT`.
- Attendance display.
- Mandatory task progress summary.
- Deadline failure handling.

Files likely affected:

- `lib/attendance/`
- `lib/tasks/`
- `app/`
- `components/attendance/`
- `supabase/migrations/`

Database requirements:

- `attendance_days`.
- Attendance recalculation function or service.
- Policy restrictions for read-only user access.

Testing requirements:

- Type checking.
- Linting.
- Attendance state machine tests.
- Deadline edge-case tests.
- Race-condition and idempotency tests.
- RLS tests.

Completion criteria:

- Attendance cannot be manually marked.
- Present only occurs when all mandatory tasks are verified.
- Missed mandatory tasks produce absent after deadline rules.

Explicit out-of-scope items:

- AI verification.
- Forest.
- Advanced analytics.

## Phase 6: AI Planning and Evidence Requirement Generation

Goal:

Introduce Gemini for structured task analysis and evidence requirement suggestions.

Scope:

- Server-only Gemini client.
- Prompt and schema definitions.
- Task analysis.
- Evidence requirement recommendation.
- User acceptance of recommendations.

Features:

- AI suggests categories, priorities, durations, and evidence.
- Outputs are validated.
- Recommendations are auditable.
- Deterministic rules run before AI for simple categories, deadlines, and evidence-policy checks.

Files likely affected:

- `lib/ai/`
- `lib/validation/`
- `lib/tasks/`
- `app/`
- `supabase/migrations/`

Database requirements:

- `ai_jobs`.
- `ai_recommendations`.

Testing requirements:

- Type checking.
- Linting.
- Schema validation tests.
- Mocked AI service tests.

Completion criteria:

- AI cannot write unvalidated data.
- AI recommendations require user or service acceptance.
- No API keys exposed to client.

Explicit out-of-scope items:

- AI visual evidence verification.
- Progress analytics.

## Phase 7: AI Evidence Verification Assistance

Goal:

Use Gemini to assist evidence verification while preserving strict reliability rules.

Scope:

- Evidence verification prompts.
- Structured verification schema.
- Confidence thresholds.
- Manual review fallback.
- Metadata retention.

Features:

- AI approves high-confidence clear evidence.
- AI rejects or routes unclear evidence.
- Verification reasons stored.

Files likely affected:

- `lib/ai/`
- `lib/evidence/`
- `lib/attendance/`
- `supabase/migrations/`

Database requirements:

- AI job references from evidence metadata.
- Verification metadata fields.

Testing requirements:

- Type checking.
- Linting.
- Schema tests.
- Threshold tests.
- Mocked verification tests.
- Attendance integration tests.

Completion criteria:

- Unclear evidence is not approved.
- AI failures do not produce approval.
- Attendance updates only after validated verification.

Explicit out-of-scope items:

- Full analytics suite.
- Forest.

## Phase 8: Focus System

Goal:

Implement task-linked focus sessions and focus evidence.

Scope:

- Focus timers.
- Focus events.
- Session summaries.
- Focus logs as evidence.

Features:

- Start, pause, resume, and finish focus sessions.
- Link sessions to tasks.
- Use focus sessions as evidence where appropriate.

Files likely affected:

- `components/focus/`
- `lib/focus/`
- `lib/evidence/`
- `app/`
- `supabase/migrations/`

Database requirements:

- `focus_sessions`.
- `focus_events`.

Testing requirements:

- Type checking.
- Linting.
- Timer state tests.
- Evidence linkage tests.

Completion criteria:

- Focus logs are auditable.
- Focus evidence cannot be faked by a client-only completion flag.
- Actual focus duration is derived from server-recorded events, not client-submitted totals.

Explicit out-of-scope items:

- Productivity Lab experiments.
- Forest visuals.

## Phase 9: Projects and Skills

Goal:

Add project tracking and skill development.

Scope:

- Projects.
- Milestones.
- Skill profiles.
- Practice logs.
- Task links.

Features:

- Project dashboards.
- Skill practice tracking.
- Evidence-based project and skill progress.

Files likely affected:

- `components/projects/`
- `components/skills/`
- `lib/projects/`
- `lib/skills/`
- `app/`
- `supabase/migrations/`

Database requirements:

- `projects`.
- `project_milestones`.
- `skills`.
- `skill_practice_logs`.

Testing requirements:

- Type checking.
- Linting.
- Ownership tests.
- Linkage tests.

Completion criteria:

- Projects and skills link to verified tasks.
- Progress distinguishes verified work from claims.

Explicit out-of-scope items:

- Advanced AI coaching.
- Forest.

## Phase 10: Body and Mindset

Goal:

Implement body consistency and mindset reflection features safely.

Scope:

- Body logs.
- Mindset reflections.
- Task links.
- Safety-aware copy.

Features:

- Body consistency records.
- Reflection prompts.
- Failure and recovery notes.

Files likely affected:

- `components/body/`
- `components/mindset/`
- `lib/body/`
- `lib/mindset/`
- `app/`
- `supabase/migrations/`

Database requirements:

- `body_logs`.
- `mindset_reflections`.

Testing requirements:

- Type checking.
- Linting.
- Validation tests.
- Privacy review.

Completion criteria:

- No medical diagnosis.
- No shame-based language.
- Private reflections protected by RLS.

Explicit out-of-scope items:

- Medical advice.
- Public sharing.

## Phase 11: Analytics and Productivity Lab

Goal:

Add analytical views and controlled productivity experiments.

Scope:

- Daily analytics snapshots.
- Attendance trends.
- Verification rates.
- Focus patterns.
- Experiment tracking.

Features:

- Progress analytics.
- Rejection reason analysis.
- Schedule experiment summaries.
- AI progress and failure analysis.

Files likely affected:

- `components/analytics/`
- `components/productivity-lab/`
- `lib/analytics/`
- `lib/ai/`
- `app/`
- `supabase/migrations/`

Database requirements:

- `analytics_daily_snapshots`.
- `productivity_experiments`.
- `productivity_experiment_observations`.

Testing requirements:

- Type checking.
- Linting.
- Metric calculation tests.
- AI analysis schema tests.

Completion criteria:

- Analytics separate verified, pending, rejected, and missed work.
- AI does not claim causation from correlation.

Explicit out-of-scope items:

- Public benchmarks.
- Medical or psychological claims.

## Phase 12: Forest and Free Library

Goal:

Implement mature discipline forest visualization and free library.

Scope:

- Forest growth from verified records.
- Category groves.
- Library content and templates.

Features:

- Trees grow from verified effort.
- Library resources are separate from private data.
- Forest avoids childish gamification.

Files likely affected:

- `components/forest/`
- `components/library/`
- `lib/forest/`
- `lib/library/`
- `app/`
- `supabase/migrations/`

Database requirements:

- `forest_trees`.
- `forest_growth_events`.
- `streak_counters`.
- Optional `library_items` if content is database-managed.

Testing requirements:

- Type checking.
- Linting.
- Forest derivation tests.
- Access control tests for library versus private data.

Completion criteria:

- Forest reflects verified effort only.
- Free library contains no private user data.

Explicit out-of-scope items:

- Social sharing.
- Public leaderboards.

## Phase 13: Hardening, Audit, and Release Readiness

Goal:

Prepare the product for reliable private use.

Scope:

- Security review.
- RLS audit.
- Evidence privacy audit.
- Attendance bypass audit.
- AI reliability review.
- Performance tuning.

Features:

- Improved error handling.
- Export and deletion workflows where required.
- Final accessibility pass.

Files likely affected:

- Entire application as needed.
- Documentation.
- Tests.
- Database migrations.

Database requirements:

- Policy review.
- Index review.
- Retention and deletion rules.

Testing requirements:

- Type checking.
- Linting.
- Full test suite.
- Build.
- RLS tests.
- Security regression tests.

Completion criteria:

- No known normal-user attendance bypass.
- Evidence remains private.
- AI outputs are validated and audited.
- Release risks documented.

Explicit out-of-scope items:

- New major product systems.
- Stack replacement.

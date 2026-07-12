# Discipline OS Database Schema

## Design Principles

- PostgreSQL is the source of truth.
- Every user-owned table has a `user_id` referencing `auth.users(id)`.
- RLS is enabled on all user-owned tables.
- Attendance is derived from mandatory task verification.
- Evidence records are private and auditable.
- AI outputs are stored as validated structured data with metadata.

## Enums

```sql
create type task_state as enum (
  'NOT_STARTED',
  'IN_PROGRESS',
  'EVIDENCE_REQUIRED',
  'UNDER_REVIEW',
  'VERIFIED',
  'REJECTED'
);

create type attendance_status as enum (
  'PENDING',
  'PRESENT',
  'ABSENT',
  'EXCUSED',
  'LOCKED'
);

create type evidence_type as enum (
  'SCREENSHOT',
  'PHOTOGRAPH',
  'FOCUS_TIMER_LOG',
  'PROJECT_PROGRESS',
  'KNOWLEDGE_CHECK',
  'WRITTEN_EXPLANATION',
  'INTERNAL_EVENT'
);

create type verification_status as enum (
  'PENDING',
  'APPROVED',
  'REJECTED',
  'NEEDS_MANUAL_REVIEW'
);

create type task_source as enum (
  'USER_CREATED',
  'AI_SUGGESTED',
  'PROJECT_DERIVED',
  'ROUTINE_DERIVED',
  'SKILL_DERIVED',
  'BODY_DERIVED',
  'MINDSET_DERIVED'
);

create type ai_job_type as enum (
  'TASK_ANALYSIS',
  'EVIDENCE_REQUIREMENT',
  'EVIDENCE_VERIFICATION',
  'PROGRESS_ANALYSIS',
  'FAILURE_ANALYSIS',
  'SCHEDULE_RECOMMENDATION'
);

create type attendance_policy_type as enum (
  'WORKDAY',
  'REST_DAY',
  'PAUSED',
  'EXCUSED'
);
```

`EXCUSED` and `LOCKED` are reserved administrative or policy states and must not be exposed as normal user controls.

## Core Tables

### profiles

Stores user profile metadata.

Columns:

- `id uuid primary key references auth.users(id) on delete cascade`
- `display_name text`
- `timezone text not null default 'UTC'`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`

RLS:

- Users can select and update only their own profile.

### tasks

Stores all daily, project, skill, body, and mindset tasks.

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `title text not null`
- `description text`
- `task_date date`
- `category text not null`
- `source task_source not null default 'USER_CREATED'`
- `state task_state not null default 'NOT_STARTED'`
- `is_mandatory boolean not null default false`
- `priority integer not null default 3`
- `deadline_at timestamptz`
- `timezone_at_generation text`
- `attendance_cutoff_at timestamptz`
- `estimated_minutes integer`
- `project_id uuid references projects(id) on delete set null`
- `skill_id uuid references skills(id) on delete set null`
- `routine_id uuid references routines(id) on delete set null`
- `verified_at timestamptz`
- `rejected_at timestamptz`
- `rejection_reason text`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`

Indexes:

- `(user_id, task_date)`
- `(user_id, state)`
- `(user_id, is_mandatory, task_date)`
- `(user_id, deadline_at)`
- `(user_id, attendance_cutoff_at)`
- `(project_id)`
- `(skill_id)`
- `(routine_id)`

RLS:

- Users can manage only their own tasks.
- State transitions should be constrained by server logic or database functions.
- Client-writeable policies must not allow direct writes to `state = 'VERIFIED'`, `verified_at`, `rejected_at`, or `rejection_reason`.

### evidence_requirements

Defines required evidence for a task or task template.

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `task_id uuid references tasks(id) on delete cascade`
- `evidence_type evidence_type not null`
- `instructions text not null`
- `required_count integer not null default 1`
- `ai_generated boolean not null default false`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, task_id)`
- `(user_id, evidence_type)`

RLS:

- Users can read requirements for their own tasks.
- Creation and update must be validated server-side.

### evidence_submissions

Stores evidence submissions and verification results.

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `task_id uuid not null references tasks(id) on delete cascade`
- `requirement_id uuid references evidence_requirements(id) on delete set null`
- `evidence_type evidence_type not null`
- `storage_bucket text`
- `storage_path text`
- `structured_payload jsonb`
- `content_hash text`
- `superseded_by uuid references evidence_submissions(id) on delete set null`
- `reuse_of_evidence_id uuid references evidence_submissions(id) on delete set null`
- `status verification_status not null default 'PENDING'`
- `verification_reason text`
- `verification_metadata jsonb`
- `ai_job_id uuid references ai_jobs(id) on delete set null`
- `reviewed_by uuid references auth.users(id) on delete set null`
- `reviewed_at timestamptz`
- `submitted_at timestamptz not null default now()`
- `deleted_at timestamptz`

Indexes:

- `(user_id, task_id)`
- `(user_id, status)`
- `(task_id, submitted_at desc)`
- `(user_id, content_hash)`

RLS:

- Users can select and insert evidence for their own tasks.
- Users cannot approve their own evidence directly through client-writeable policies.
- Updates to verification fields require server-side privileged paths or dedicated reviewer policies.
- Users cannot directly mark an evidence submission as a reuse of another submission; reuse must be server-approved and same-owner.
- A partial unique index should prevent more than one active `PENDING` or `NEEDS_MANUAL_REVIEW` submission for the same `task_id` and `requirement_id`.
- Duplicate `content_hash` values for different tasks must route to manual review unless explicitly allowed by a server-side policy.

### attendance_day_policies

Stores planned workday, rest day, pause, or excused policies. This table does not mark attendance present.

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `policy_date date not null`
- `policy_type attendance_policy_type not null`
- `reason text`
- `source text not null default 'USER_PLAN'`
- `created_by uuid references auth.users(id) on delete set null`
- `created_at timestamptz not null default now()`
- `unique(user_id, policy_date)`

Indexes:

- `(user_id, policy_date desc)`
- `(user_id, policy_type)`

RLS:

- Users can read their own policies.
- Creation and update must be constrained so users cannot retroactively create rest days after cutoff without an audited privileged path.

### attendance_days

Stores derived attendance per user per day.

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `attendance_date date not null`
- `status attendance_status not null default 'PENDING'`
- `mandatory_task_count integer not null default 0`
- `verified_mandatory_count integer not null default 0`
- `absent_reason text`
- `computed_at timestamptz not null default now()`
- `finalized_at timestamptz`
- `finalization_key text`
- `locked_at timestamptz`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`
- `unique(user_id, attendance_date)`

Indexes:

- `(user_id, attendance_date desc)`
- `(user_id, status)`
- `(user_id, finalization_key)`

RLS:

- Users can read their own attendance.
- Users cannot directly update attendance through normal client policies.

### task_state_events

Audit log for task state transitions.

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `task_id uuid not null references tasks(id) on delete cascade`
- `from_state task_state`
- `to_state task_state not null`
- `reason text`
- `metadata jsonb`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, task_id, created_at desc)`

RLS:

- Users can read their own events.
- Inserts should happen through server-side transition logic.

## Focus Tables

### focus_sessions

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `task_id uuid references tasks(id) on delete set null`
- `planned_minutes integer`
- `actual_minutes integer`
- `started_at timestamptz not null`
- `ended_at timestamptz`
- `status text not null`
- `interruption_count integer not null default 0`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, started_at desc)`
- `(user_id, task_id)`

Rules:

- `actual_minutes` must be derived from server-recorded `focus_events`, not trusted from the client.
- Completed sessions must reject impossible event sequences such as finish before start or overlapping active sessions for the same user.

### focus_events

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `focus_session_id uuid not null references focus_sessions(id) on delete cascade`
- `event_type text not null`
- `event_at timestamptz not null default now()`
- `sequence_number integer not null`
- `metadata jsonb`

Indexes:

- `(user_id, focus_session_id, event_at)`
- `unique(focus_session_id, sequence_number)`

## Projects and Skills

### projects

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `name text not null`
- `description text`
- `status text not null default 'ACTIVE'`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`

Indexes:

- `(user_id, status)`

### project_milestones

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `project_id uuid not null references projects(id) on delete cascade`
- `title text not null`
- `due_at timestamptz`
- `completed_at timestamptz`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, project_id)`

### project_progress_logs

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `project_id uuid not null references projects(id) on delete cascade`
- `task_id uuid references tasks(id) on delete set null`
- `summary text not null`
- `artifact_url text`
- `metadata jsonb`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, project_id, created_at desc)`

### skills

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `name text not null`
- `description text`
- `stage text`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`

Indexes:

- `(user_id, name)`

### skill_practice_logs

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `skill_id uuid not null references skills(id) on delete cascade`
- `task_id uuid references tasks(id) on delete set null`
- `minutes integer`
- `reflection text`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, skill_id, created_at desc)`

### knowledge_checks

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `skill_id uuid references skills(id) on delete set null`
- `title text not null`
- `prompt text not null`
- `answer_key jsonb`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, skill_id)`

### knowledge_check_attempts

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `knowledge_check_id uuid not null references knowledge_checks(id) on delete cascade`
- `task_id uuid references tasks(id) on delete set null`
- `response jsonb not null`
- `score numeric`
- `review_status verification_status not null default 'PENDING'`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, knowledge_check_id, created_at desc)`

## Body and Mindset

### body_logs

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `task_id uuid references tasks(id) on delete set null`
- `log_date date not null`
- `category text not null`
- `notes text`
- `metadata jsonb`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, log_date desc)`
- `(user_id, category)`

### mindset_reflections

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `reflection_date date not null`
- `prompt text`
- `content text not null`
- `mood_label text`
- `energy_level integer`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, reflection_date desc)`

## Routines and Recurrence

### routines

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `name text not null`
- `category text not null`
- `is_mandatory_default boolean not null default false`
- `recurrence_rule text not null`
- `active boolean not null default true`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`

Indexes:

- `(user_id, active)`

## AI Tables

### ai_jobs

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `job_type ai_job_type not null`
- `status text not null default 'PENDING'`
- `input_metadata jsonb`
- `validated_output jsonb`
- `error_message text`
- `model_name text`
- `created_at timestamptz not null default now()`
- `completed_at timestamptz`

Indexes:

- `(user_id, job_type, created_at desc)`
- `(user_id, status)`

### ai_recommendations

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `ai_job_id uuid references ai_jobs(id) on delete set null`
- `recommendation_type text not null`
- `title text not null`
- `body text not null`
- `confidence numeric`
- `accepted_at timestamptz`
- `dismissed_at timestamptz`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, recommendation_type, created_at desc)`

## Forest and Analytics

### forest_trees

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `category text not null`
- `growth_stage integer not null default 1`
- `source_attendance_date date`
- `source_task_id uuid references tasks(id) on delete set null`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`

Indexes:

- `(user_id, category)`
- `(user_id, source_attendance_date)`
- `unique(user_id, source_attendance_date, source_task_id)`

### forest_growth_events

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `forest_tree_id uuid references forest_trees(id) on delete cascade`
- `source_attendance_date date`
- `source_task_id uuid references tasks(id) on delete set null`
- `event_type text not null`
- `created_at timestamptz not null default now()`
- `unique(user_id, source_attendance_date, source_task_id, event_type)`

Indexes:

- `(user_id, created_at desc)`

### streak_counters

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `scope text not null`
- `current_count integer not null default 0`
- `best_count integer not null default 0`
- `last_counted_date date`
- `updated_at timestamptz not null default now()`
- `unique(user_id, scope)`

Indexes:

- `(user_id, scope)`

### analytics_daily_snapshots

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `snapshot_date date not null`
- `metrics jsonb not null`
- `created_at timestamptz not null default now()`
- `unique(user_id, snapshot_date)`

Indexes:

- `(user_id, snapshot_date desc)`

### productivity_experiments

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `title text not null`
- `hypothesis text`
- `start_date date not null`
- `end_date date`
- `status text not null default 'ACTIVE'`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, status)`
- `(user_id, start_date desc)`

### productivity_experiment_observations

Columns:

- `id uuid primary key default gen_random_uuid()`
- `user_id uuid not null references auth.users(id) on delete cascade`
- `experiment_id uuid not null references productivity_experiments(id) on delete cascade`
- `observation_date date not null`
- `metrics jsonb not null`
- `notes text`
- `created_at timestamptz not null default now()`

Indexes:

- `(user_id, experiment_id, observation_date desc)`

## Ownership Rules

- A child record must belong to the same `user_id` as its parent record.
- Application logic or database triggers should reject cross-user references.
- Evidence storage paths should include the owning user id, evidence id, and a non-guessable object name.
- AI jobs must only reference user-owned context.

## Migration Ordering Notes

The schema is a conceptual target, not a single migration file. Implement migrations in dependency order:

1. Enums and base user-owned tables such as `profiles`, `projects`, `skills`, and `routines`.
2. `tasks`.
3. Evidence, attendance, focus, body, mindset, forest, analytics, and AI tables.
4. Foreign keys that depend on later-created tables, if any, using `alter table`.
5. RLS policies, storage policies, triggers, and indexes.

## RLS Requirements

Enable RLS for every user-owned table:

```sql
alter table tasks enable row level security;
```

Default user policy pattern:

```sql
create policy "Users can read own rows"
on tasks for select
using (user_id = auth.uid());

create policy "Users can insert own rows"
on tasks for insert
with check (user_id = auth.uid());

create policy "Users can update own rows"
on tasks for update
using (user_id = auth.uid())
with check (user_id = auth.uid());
```

Restricted tables and fields:

- `attendance_days`: read-only to normal users.
- `task_state_events`: append-only through server logic.
- `evidence_submissions.status`, `verification_reason`, `reviewed_by`, and `reviewed_at`: not directly user-updateable.
- `ai_jobs.validated_output`: server-written only.
- Default ownership-based update policies are not sufficient for `tasks`, `evidence_submissions`, `attendance_days`, `focus_sessions`, or `focus_events`. Sensitive transitions should use server-side functions, RPCs, or narrowly scoped policies.

## Database Integrity Checks

Recommended constraints:

- `priority between 1 and 5`.
- `estimated_minutes > 0`.
- `required_count > 0`.
- `energy_level between 1 and 5`.
- `confidence between 0 and 1`.
- `deadline_at is null or deadline_at >= created_at` for newly created tasks, where product rules allow.

Recommended triggers:

- Maintain `updated_at`.
- Validate same-owner foreign keys.
- Create task state events on state changes.
- Recompute attendance after mandatory task or evidence verification changes.
- Reject cross-user foreign keys even when RLS would hide the parent row.
- Maintain idempotent forest growth and streak counters from finalized attendance or verified source tasks.

# Discipline OS Architecture

## Approved Stack

- Next.js.
- TypeScript.
- Tailwind CSS.
- shadcn/ui.
- Supabase.
- Supabase Auth.
- PostgreSQL.
- Supabase Storage.
- Gemini API.
- Docker.
- Git.

No replacement of this stack should occur without explicit approval.

## Architectural Principles

- PostgreSQL is the source of truth.
- Attendance is derived from verified mandatory tasks.
- Client code must never receive secrets or raw service-role privileges.
- Evidence storage is private by default.
- AI calls run only through server-side code.
- Structured AI output must be validated before use.
- RLS must enforce ownership at the database layer.
- Demo data must be explicitly labeled as demo data.

## High-Level Architecture

```mermaid
flowchart TD
  Client["Next.js Client"] --> Server["Next.js Server Actions / Route Handlers"]
  Server --> Auth["Supabase Auth"]
  Server --> DB["PostgreSQL via Supabase"]
  Server --> Storage["Private Supabase Storage"]
  Server --> AI["Gemini API"]
  DB --> RLS["Row Level Security"]
  Storage --> SignedURLs["Signed / Controlled URLs"]
```

## Application Layers

### Presentation Layer

Responsibilities:

- Render command center, task views, analytics, forest, skills, body, and mindset screens.
- Display state derived from server data.
- Collect user inputs for tasks, evidence, reflections, and project updates.
- Never perform trusted verification on the client.

Technologies:

- Next.js App Router.
- React Server Components where appropriate.
- Client components only for interactive controls.
- Tailwind CSS and shadcn/ui.

### Server Application Layer

Responsibilities:

- Authenticate requests.
- Enforce action authorization.
- Validate inputs.
- Run attendance derivation.
- Create signed evidence upload and read URLs.
- Call Gemini API.
- Validate AI outputs.
- Write database changes.

Recommended boundaries:

- `app/` for routes and pages.
- `components/` for shared UI.
- `lib/supabase/` for Supabase clients.
- `lib/validation/` for schemas.
- `lib/ai/` for AI prompts, schemas, and service functions.
- `lib/attendance/` for attendance derivation.
- `lib/evidence/` for evidence handling.
- `lib/tasks/` for task state transitions.

### Data Layer

Responsibilities:

- Store users, tasks, evidence, attendance, focus sessions, skills, projects, body logs, mindset reflections, analytics inputs, and AI outputs.
- Enforce ownership with RLS.
- Support auditability.
- Preserve private evidence references.

Supabase client usage:

- Browser client for user-scoped reads and writes allowed by RLS.
- Server client for authenticated server-side operations.
- Service-role client only in server-only contexts for narrowly scoped administrative tasks.

### Storage Layer

Responsibilities:

- Store private screenshots and photographs.
- Keep evidence inaccessible by public URL.
- Use signed URLs or controlled proxy access.
- Delete evidence when requested by user and allowed by retention rules.

Storage buckets:

- `evidence-private`: private user evidence.
- `exports-private`: private generated exports, if needed.

Evidence threat model:

- Public bucket exposure would leak private screenshots or photographs.
- Long-lived signed URLs could be copied outside the app.
- Predictable storage paths could allow object enumeration if a policy is misconfigured.
- Logs, traces, or AI prompts could accidentally retain sensitive image content.
- Cross-user database references could attach one user's evidence to another user's task.

Required mitigations:

- Buckets are private.
- Signed URLs are short-lived and generated only after ownership checks.
- Signed URLs are never stored in the database, logs, AI metadata, or long-lived client state.
- Evidence preview routes should re-check authorization before minting a fresh URL.
- Storage paths include the user id, evidence id, and a non-guessable object name.
- Private image content is not written to application logs.
- Same-owner checks are enforced for task, requirement, evidence, and AI job relationships.
- Evidence deletion removes or tombstones database references and deletes storage objects where policy allows.

### AI Layer

Responsibilities:

- Task categorization.
- Evidence requirement recommendation.
- Evidence verification assistance.
- Progress analysis.
- Failure analysis.
- Schedule and focus recommendations.

AI must not directly mutate trusted state. The application should validate output and apply changes through explicit service functions.

## Authentication and Authorization

Authentication:

- Supabase Auth is the identity provider.
- Every user-owned record references `auth.users.id`.

Authorization:

- RLS policies enforce `user_id = auth.uid()`.
- Server logic may add stricter checks.
- Evidence access requires ownership and purpose.
- Developer review tools must be separate from normal user flows.

## Attendance Engine Placement

Attendance should be implemented as a server-side domain service and optionally supported by database functions.

Rules:

- Task state transitions are validated server-side.
- Attendance records are recalculated after mandatory task changes, evidence verification changes, deadline expiry, or routine generation.
- Attendance is derived; users cannot set it directly.

## Evidence Verification Flow

```mermaid
sequenceDiagram
  participant User
  participant App
  participant Storage
  participant DB
  participant AI

  User->>App: Submit evidence
  App->>Storage: Upload to private bucket
  App->>DB: Create evidence record
  App->>DB: Move task to UNDER_REVIEW
  App->>AI: Request verification assistance
  AI-->>App: Structured result
  App->>App: Validate result
  App->>DB: Store result and reason
  App->>DB: Update task state if accepted
  App->>DB: Recalculate attendance
```

## Observability and Auditability

Store audit records for:

- Task state transitions.
- Evidence submission.
- Evidence verification results.
- Attendance recalculation.
- AI requests and validated outputs.
- Manual review decisions.

Do not log private image content. Log metadata, hashes, references, and reasons where useful.

## Docker

Docker should support local development and consistent deployment packaging.

Expected services:

- Next.js app.
- Supabase local development stack when needed.

Docker must not bake secrets into images.

## Git

Git is used for version control. Documentation, schema migrations, application code, and configuration should be committed in coherent changes.

## Security Requirements

- Store API keys only in server environment variables.
- Do not expose Gemini keys or Supabase service-role keys to client code.
- Use private storage buckets.
- Use short-lived signed URLs.
- Keep RLS enabled on all user-owned tables.
- Validate all client-submitted data.
- Treat AI output as untrusted.

## Technical Realism Constraints

- AI verification cannot guarantee truth; unclear evidence must route to rejection or manual review.
- Screenshots and photographs can be manipulated, so verification records should preserve reasons and metadata rather than claiming certainty.
- Focus timers prove recorded interaction time, not perfect attention.
- Supabase RLS reduces risk but does not replace server-side validation for sensitive state transitions.
- Attendance recalculation must be idempotent because retries and delayed reviews are expected.
- Single-user-first delivery should keep services narrow and phase-scoped; avoid implementing admin or multi-user abstractions before a phase requires them.

## Deterministic Domain Rules

These systems must use deterministic application or database logic:

- Authentication and authorization.
- Task state transition validity.
- Evidence ownership and duplicate detection.
- Attendance status and finalization.
- Deadline handling.
- Minimum Viable Day eligibility.
- Focus duration calculation.
- Streaks and forest source events.
- Basic analytics counts.

AI may generate recommendations, explanations, summaries, and verification assistance only after deterministic gates pass.

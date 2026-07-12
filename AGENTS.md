# Repository Instructions for Codex

## Product

Discipline OS is a private AI-powered productivity, discipline, body, mindset, and skill-development web app.

Core principle: progress must be proven, not claimed.

## Stack

Use Next.js, TypeScript, Tailwind CSS, shadcn/ui, Supabase, Supabase Auth, PostgreSQL, Supabase Storage, Gemini API, Docker, and Git. Do not replace the stack without explicit approval.

## Workflow

Before editing:

1. Inspect the repository.
2. Read relevant docs.
3. Check Git status when available.
4. Identify the active development phase.
5. State likely files to change.

After editing:

1. Run type checking.
2. Run linting.
3. Run relevant tests.
4. Run build when appropriate.
5. Review the diff.
6. Fix errors caused by the change.
7. Update docs when needed.

## Development Rules

- Implement only the requested phase or task.
- Do not silently build future features.
- Reuse existing components and architecture.
- Keep TypeScript strict.
- Do not expose secrets to client code.
- Do not hardcode API keys.
- Do not create fake backend functionality.
- Label demo data explicitly.
- Preserve working behavior unless change is required.

## Attendance Rules

- Users cannot manually mark attendance.
- Mandatory tasks require verification.
- Valid task states: `NOT_STARTED`, `IN_PROGRESS`, `EVIDENCE_REQUIRED`, `UNDER_REVIEW`, `VERIFIED`, `REJECTED`.
- Attendance is `PRESENT` only when every mandatory task for the day is `VERIFIED`.
- Optional tasks never affect attendance.
- Rejected evidence requires a reason and may be resubmitted.
- Do not add normal UI attendance overrides.

## Evidence and Privacy

- Evidence requirements must match the task.
- Prefer internal app data over photographs when appropriate.
- Store evidence privately.
- Use signed or controlled-access URLs.
- Respect evidence deletion.
- Do not log private image content unnecessarily.

## AI Rules

- AI runs server-side only.
- Validate structured AI outputs before use.
- Treat AI verification as probabilistic.
- Store verification reasons and metadata.
- AI must not diagnose, invent evidence, claim causation from correlation, approve unclear evidence, or shame users.

## UI Direction

Premium, cinematic, minimal, editorial, focused, analytical.

Use deep charcoal backgrounds, soft off-white text, muted blue for focus, restrained green for verification, amber for warnings, and red only for rejection or critical states.

Avoid neon UI, excessive gradients, excessive glassmorphism, childish gamification, clutter, and unnecessary animation.

## Key Docs

- `PRODUCT_SPEC.md`
- `ARCHITECTURE.md`
- `DATABASE_SCHEMA.md`
- `AI_SYSTEM.md`
- `ATTENDANCE_ENGINE.md`
- `DESIGN_SYSTEM.md`
- `DEVELOPMENT_PHASES.md`

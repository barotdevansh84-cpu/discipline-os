# Discipline OS AI System

## Purpose

AI in Discipline OS improves planning, evidence selection, verification assistance, progress analysis, and failure analysis. AI supports discipline, but it is not the source of truth.

AI output must be treated as probabilistic and untrusted until validated by application schemas and product rules.

## Responsibilities

AI may:

- Categorize tasks.
- Suggest task priority.
- Recommend focus methods.
- Suggest evidence requirements.
- Analyze progress.
- Detect recurring patterns.
- Recommend schedule changes.
- Assist evidence verification.
- Explain failure patterns without shame.

AI must not:

- Diagnose medical conditions.
- Invent scientific evidence.
- Claim correlation proves causation.
- Approve unclear evidence for motivational reasons.
- Shame users.
- Override attendance rules.
- Mutate verified state directly.
- Access private evidence unless needed for the specific user-requested or system-required verification flow.

## Server-Side Boundary

All Gemini API calls must happen server-side.

Required safeguards:

- API keys stored only in server environment variables.
- Minimal relevant user context.
- No secrets in prompts.
- No unnecessary private image retention.
- Structured output validation.
- Audit metadata for AI decisions.
- Rate limits, input hashing, and caching for repeated requests.
- Token budgets per job type.
- Deterministic prechecks before model calls.

## Structured Output Schemas

Schemas should be implemented in TypeScript validation code, such as Zod, before any AI result affects application state.

### Task Analysis Output

```ts
type TaskAnalysisOutput = {
  category: "focus" | "project" | "skill" | "body" | "mindset" | "admin" | "other";
  suggestedPriority: 1 | 2 | 3 | 4 | 5;
  estimatedMinutes: number;
  isEvidenceRequired: boolean;
  reasoning: string;
  risks: string[];
};
```

Validation rules:

- `estimatedMinutes` must be positive and bounded.
- `reasoning` must be concise.
- Unknown categories map to `other`.

### Evidence Requirement Output

```ts
type EvidenceRequirementOutput = {
  evidenceType:
    | "SCREENSHOT"
    | "PHOTOGRAPH"
    | "FOCUS_TIMER_LOG"
    | "PROJECT_PROGRESS"
    | "KNOWLEDGE_CHECK"
    | "WRITTEN_EXPLANATION"
    | "INTERNAL_EVENT";
  instructions: string;
  requiredCount: number;
  privacyRisk: "LOW" | "MEDIUM" | "HIGH";
  rationale: string;
};
```

Rules:

- Prefer internal application evidence when appropriate.
- Do not request photographs when another method is more appropriate.
- `requiredCount` must be at least 1.
- High privacy risk evidence should require clear justification.

### Evidence Verification Output

```ts
type EvidenceVerificationOutput = {
  decision: "APPROVED" | "REJECTED" | "NEEDS_MANUAL_REVIEW";
  confidence: number;
  reason: string;
  observedSignals: string[];
  missingSignals: string[];
  metadata: {
    evidenceType: string;
    modelName: string;
    evaluatedAt: string;
  };
};
```

Rules:

- Confidence must be between 0 and 1.
- Low confidence must become `NEEDS_MANUAL_REVIEW`.
- Unclear evidence must not be approved.
- The reason must be stored.

### Progress Analysis Output

```ts
type ProgressAnalysisOutput = {
  summary: string;
  verifiedWins: string[];
  recurringFriction: string[];
  suggestedAdjustments: string[];
  cautions: string[];
};
```

Rules:

- Must distinguish verified work from submitted or rejected work.
- Must avoid causation claims unless supported by explicit evidence.

### Failure Analysis Output

```ts
type FailureAnalysisOutput = {
  likelyFailureModes: string[];
  evidenceFromHistory: string[];
  recommendedRecoveryActions: string[];
  scheduleAdjustmentIdeas: string[];
  toneCheck: "SUPPORTIVE";
};
```

Rules:

- No shame language.
- No medical diagnosis.
- Recovery actions must be practical and bounded.

## Task Analysis

Inputs:

- Task title and description.
- User-selected category, if any.
- Historical task patterns.
- Current schedule.
- Recent focus performance.

Outputs:

- Category.
- Priority suggestion.
- Estimated duration.
- Evidence requirement suggestion.
- Risks or ambiguity.

Task analysis must not automatically create mandatory obligations without user acceptance or routine rules.

## Evidence Requirement Generation

Evidence requirements should be chosen by task context:

- Digital creation: screenshot or project progress.
- Coding or writing: project progress, screenshot, or internal event.
- Study: knowledge check, written explanation, or focus log.
- Exercise or real-world activity: focus log, written reflection, or photograph only when necessary.
- Reflection: written explanation.

AI may recommend, but product rules decide whether the evidence type is allowed.

## Evidence Verification

Evidence verification is a decision-support process.

Verification flow:

1. Load task, requirement, and evidence metadata.
2. Run deterministic prechecks for ownership, requirement match, duplicate content, missing files, deadline policy, and allowed evidence type.
3. Fetch private evidence only if required.
4. Send minimal context to Gemini.
5. Validate structured output.
6. Apply confidence thresholds and policy gates.
7. Store reason and metadata.
8. Approve, reject, or route to manual review.

Recommended thresholds:

- `confidence >= 0.85`: eligible for approval if no policy violation exists.
- `0.55 <= confidence < 0.85`: manual review.
- `confidence < 0.55`: reject or manual review depending on evidence type.

AI must not approve:

- Missing evidence.
- Evidence unrelated to the task.
- Evidence with unclear match.
- Evidence where privacy or safety policy requires human review.
- Duplicate evidence reused for a different mandatory task without explicit server-side approval.
- Evidence that fails deterministic policy checks, regardless of model confidence.

## Deterministic Before AI

The following must be deterministic, not AI-powered:

- Attendance status.
- Deadline misses.
- Task state transition validity.
- Ownership and RLS authorization.
- Minimum Viable Day eligibility.
- Duplicate evidence detection.
- Focus duration calculation.
- Streak counts.
- Forest source events.
- Basic analytics counts and rates.

AI may explain, summarize, or recommend based on these facts, but must not decide them.

## Cost and Token Controls

AI jobs should minimize cost and private data exposure.

Rules:

- Hash normalized inputs and reuse recent equivalent results where safe.
- Use short prompts with only task-relevant context.
- Summarize history before sending it to Gemini.
- Batch low-risk recommendations when possible.
- Apply per-user and per-job rate limits.
- Do not send full evidence images for tasks that can be verified from internal structured data.
- Store model name, token estimates when available, and job reason for later cost review.

## Progress Analysis

Progress analysis should use:

- Attendance records.
- Verified task counts.
- Rejected evidence reasons.
- Focus sessions.
- Skill practice logs.
- Project milestones.
- Body logs.
- Mindset reflections.

The analysis must clearly label:

- Verified patterns.
- Probable patterns.
- Uncertain observations.

## Failure Analysis

Failure analysis should identify recurring friction:

- Underestimated duration.
- Late starts.
- Repeated evidence rejection.
- Overloaded mandatory task list.
- Skipped focus sessions.
- Deadline clustering.

The AI should recommend recovery, not punishment.

## Safety Boundaries

Medical and mental health:

- No diagnosis.
- No treatment plans.
- No medical certainty.
- Encourage professional help for urgent or serious issues.

Evidence:

- Do not approve unclear evidence.
- Do not infer sensitive traits unless directly necessary and user-provided.
- Do not retain or log image contents unnecessarily.

Motivation:

- No shame.
- No humiliation.
- No manipulative streak pressure.

## Human Review

Manual developer review should be available for debugging and quality control, but it must be separate from normal user attendance controls.

Manual review records must include:

- Reviewer id.
- Decision.
- Reason.
- Timestamp.
- Evidence id.
- Task id.

## Known Limitations

- AI visual verification can be wrong.
- Screenshots can be manipulated.
- Focus logs can prove time spent in the app, not necessarily quality.
- Written explanations can be low-fidelity evidence.
- Evidence requirements require ongoing tuning.

The system must design around these limitations instead of pretending they do not exist.

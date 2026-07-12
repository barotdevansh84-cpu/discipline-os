# Discipline OS Product Specification

## Product Definition

Discipline OS is a private AI-powered productivity, discipline, body, mindset, and skill-development web application. Its guiding principle is:

> Progress must be proven, not claimed.

The product is not a generic habit tracker. It is a verification-driven operating system for daily execution, skill development, focus, body consistency, and long-term personal analytics.

## Product Goals

- Make today's priorities understandable within five seconds.
- Require proof for meaningful progress, especially mandatory work.
- Convert evidence into verified attendance and long-term consistency.
- Use AI to adapt plans, analyze behavior, and recommend better execution strategies.
- Preserve user privacy for sensitive screenshots, photographs, reflections, and progress evidence.
- Avoid shame, false certainty, medical diagnosis, and unsupported scientific claims.

## Core Systems

### Daily Command Center

The first screen should answer:

- What must be done today?
- What is mandatory for attendance?
- What evidence is required?
- What is blocked, rejected, or waiting for review?
- What is the minimum viable day?

Primary content:

- Today's mandatory tasks.
- Optional tasks.
- Attendance status.
- Deadline status.
- Current focus recommendation.
- Evidence review status.
- Minimum Viable Day checklist.

### Task System

Tasks are the central work unit.

Task types:

- Mandatory tasks: required for attendance.
- Optional tasks: useful but not attendance-blocking.
- Recurring tasks: generated from schedules.
- Project tasks: linked to projects and milestones.
- Skill tasks: linked to skill development.
- Body tasks: linked to body consistency plans.
- Mindset tasks: linked to reflection, journaling, or cognitive practice.

Task states:

- `NOT_STARTED`
- `IN_PROGRESS`
- `EVIDENCE_REQUIRED`
- `UNDER_REVIEW`
- `VERIFIED`
- `REJECTED`

Task attributes:

- Title.
- Description.
- Category.
- Mandatory flag.
- Priority.
- Deadline.
- Estimated duration.
- Evidence requirement.
- Verification status and reason.
- Recurrence rule, when applicable.
- Source, such as user-created, AI-suggested, project-derived, or routine-derived.

Completion is not a button. A task becomes complete only when its evidence requirement is satisfied and verified.

### Evidence System

Evidence requirements depend on the task.

Supported evidence types:

- Screenshot.
- Photograph.
- Focus timer log.
- Project progress record.
- Knowledge check.
- Written explanation.
- Internal application event.

Evidence selection rules:

- Prefer internal application data when available.
- Use screenshots for digital work proof.
- Use photographs only when the real-world object or activity cannot be verified otherwise.
- Use focus timer logs for time-on-task requirements.
- Use knowledge checks for learning tasks.
- Use written explanations for reflective or reasoning-based tasks.

Evidence records must store:

- Task association.
- User owner.
- Evidence type.
- Storage reference or structured payload.
- Submission time.
- Verification result.
- Verification reason.
- AI metadata when AI is used.
- Manual review metadata when manual review is used.

### Attendance System

Users cannot manually mark attendance.

Attendance is derived from task verification:

- Attendance becomes `PRESENT` only when every mandatory task for the day is `VERIFIED`.
- Optional tasks do not affect attendance.
- If any mandatory task misses its deadline without verification, attendance becomes or remains `ABSENT`.
- If mandatory evidence is rejected, attendance remains not present until valid evidence is resubmitted and verified before applicable rules allow it.

Attendance is a derived system state, not a user-controlled achievement.

### Focus System

The focus system helps users execute tasks with controlled work sessions.

Features:

- Focus timers.
- Task-linked sessions.
- Planned versus actual duration.
- Session interruptions.
- Session completion records.
- Focus method recommendations.
- Focus logs usable as evidence.

Focus methods:

- Deep work block.
- Short sprint.
- Pomodoro-style block.
- Recovery block.
- Review block.

Focus logs must be tamper-aware. The system should record start, pause, resume, and finish events server-side where possible.

### Forest System

The Plant a Tree discipline forest visualizes proven consistency.

Principles:

- Trees represent verified effort, not claimed intent.
- Forest growth must be restrained and mature, not childish gamification.
- Tree health reflects attendance, verified streaks, and consistency.
- Missed mandatory days may affect growth, but the system should avoid shame.

Forest entities:

- Trees.
- Groves or areas for categories.
- Growth stages.
- Verified day markers.
- Recovery markers after missed days.

The forest is a visualization layer over verified records, not an independent reward system.

### Skill Development

Skills are long-term development tracks.

Features:

- Skill profiles.
- Levels or stages.
- Practice tasks.
- Knowledge checks.
- Project-linked proof.
- Reflection and review.
- AI-generated practice recommendations.

Skill progress must be based on evidence:

- Completed verified tasks.
- Project artifacts.
- Knowledge check results.
- Written explanations.
- Focused practice logs.

### Project Tracking

Projects organize multi-step work.

Features:

- Project dashboard.
- Milestones.
- Tasks.
- Progress logs.
- Evidence submissions.
- Review notes.
- AI project analysis.

Project progress must distinguish:

- Claimed progress.
- Submitted evidence.
- Verified progress.
- Blocked work.

### Body Consistency

Body consistency supports health-adjacent discipline without medical diagnosis.

Features:

- Body routines.
- Workout or mobility tasks.
- Sleep and recovery notes.
- Nutrition consistency notes.
- Photo evidence only when appropriate.
- Progress reflections.

Safety boundaries:

- No diagnosis.
- No medical claims.
- No eating disorder encouragement.
- No shame-based feedback.
- Encourage professional support where appropriate.

### Mindset Reflection

Mindset features support self-awareness, recovery, and planning.

Features:

- Daily reflections.
- Failure analysis.
- Weekly review.
- Mood or energy check-ins.
- Friction logs.
- Gratitude or grounding prompts.

AI may identify recurring patterns, but must not claim causation without evidence.

### Analytics

Analytics should help users understand execution reality.

Core analytics:

- Attendance history.
- Mandatory task verification rate.
- Optional task completion.
- Evidence rejection reasons.
- Focus time.
- Deadline misses.
- Category consistency.
- Skill progress.
- Project progress.
- Body consistency.
- Mindset reflection frequency.

Analytics must separate:

- Verified completion.
- Submitted but unverified work.
- Rejected evidence.
- Missed work.
- Optional effort.

### Productivity Lab

The Productivity Lab is an experimentation area for improving execution.

Features:

- Focus method experiments.
- Schedule experiments.
- Energy and time-of-day observations.
- AI recommendations.
- Retrospective comparisons.

Rules:

- No correlation-causation claims.
- Experiments should be framed as observations.
- Users should be able to accept, reject, or revise AI recommendations.

### Free Library

The Free Library provides reusable knowledge and templates.

Content:

- Focus protocols.
- Planning templates.
- Skill practice templates.
- Reflection prompts.
- Body consistency guidelines.
- Project review checklists.
- Evidence examples.

Library content must be clearly separated from private user data.

## Primary User Flows

### Daily Execution Flow

1. User opens today's command center.
2. User sees mandatory tasks and deadlines.
3. User starts a task.
4. User starts a focus session when useful.
5. User submits required evidence.
6. Evidence enters review.
7. Task becomes verified or rejected.
8. Attendance becomes present only when all mandatory tasks are verified.

### Evidence Resubmission Flow

1. Evidence is rejected with a reason.
2. Task moves to `REJECTED`.
3. User reviews rejection reason.
4. User submits improved evidence.
5. Task returns to `UNDER_REVIEW`.
6. Verification runs again.

### AI Planning Flow

1. User data is gathered server-side.
2. AI receives limited, relevant context.
3. AI returns structured recommendations.
4. Output is validated.
5. User reviews recommendations.
6. Accepted changes are written through normal application services.

### Weekly Review Flow

1. User reviews attendance and task verification.
2. System summarizes patterns.
3. AI suggests schedule, focus, or evidence improvements.
4. User adjusts routines and priorities.

## Non-Goals

- Manual attendance override in the normal user interface.
- Public evidence sharing.
- Fake backend functionality.
- Unverified completion badges.
- Medical diagnosis.
- Shame-based motivation.
- Replacing human judgment for unclear evidence.


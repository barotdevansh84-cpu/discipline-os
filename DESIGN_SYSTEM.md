# Discipline OS Design System

## Direction

Discipline OS should feel premium, cinematic, minimal, editorial, focused, and analytical.

The interface should help the user understand today's priority within five seconds.

## Visual Principles

- Dark, calm, and precise.
- Dense enough for daily use, but not cluttered.
- Editorial hierarchy over decorative noise.
- Verification states are clear but restrained.
- Forest and progress visuals are mature, not childish.
- Motion supports orientation only.

Avoid:

- Neon UI.
- Excessive gradients.
- Excessive glassmorphism.
- Childish gamification.
- Dashboard clutter.
- Unnecessary animation.

## Color Tokens

Base:

- `--background`: deep charcoal, `#0F1115`.
- `--surface`: elevated charcoal, `#171A21`.
- `--surface-muted`: muted panel, `#1F242C`.
- `--border`: subtle graphite, `#2B313A`.
- `--text`: soft off-white, `#F2F0EA`.
- `--text-muted`: warm gray, `#A8A39A`.
- `--text-subtle`: dim gray, `#746F68`.

Semantic:

- `--focus`: muted blue, `#6C8FBF`.
- `--focus-soft`: deep blue surface, `#1D2A3A`.
- `--verified`: restrained green, `#6FA77A`.
- `--verified-soft`: deep green surface, `#1F3327`.
- `--warning`: amber, `#C99A4A`.
- `--warning-soft`: deep amber surface, `#3A2D1A`.
- `--rejected`: restrained red, `#C76161`.
- `--rejected-soft`: deep red surface, `#3A2020`.

Usage:

- Red only for rejection and critical states.
- Green only for verified completion.
- Amber for warnings, pending deadlines, and review tension.
- Muted blue for focus, active work, and primary actions.

## Typography

Recommended approach:

- Use a refined sans-serif for interface text.
- Use an editorial serif or strong display style sparingly for major headings only if it fits the final brand.
- Maintain high legibility on dark backgrounds.

Scale:

- Page title: 32 to 44 px.
- Section title: 20 to 28 px.
- Card title: 16 to 18 px.
- Body: 14 to 16 px.
- Metadata: 12 to 13 px.

Rules:

- Letter spacing should be 0 by default.
- Avoid viewport-scaled font sizes.
- Do not use hero-scale type inside dense panels.
- Keep line length readable.

## Spacing

Base spacing unit: 4 px.

Common spacing:

- `4`: compact inline spacing.
- `8`: tight grouped controls.
- `12`: card inner rhythm.
- `16`: standard component padding.
- `24`: section spacing.
- `32`: major layout spacing.
- `48`: page-level breathing room.

Cards should generally use border radius of 8 px or less unless the component library requires otherwise.

## Layout

Command center:

- Top priority section must appear first.
- Mandatory tasks must be visually distinct from optional tasks.
- Attendance status must be visible but not gamified.
- Review and rejection states must be prominent enough to act on.

Responsive behavior:

- Mobile first for daily execution.
- Desktop supports analytics density and side-by-side review.
- Avoid overlapping content.
- Use stable dimensions for timers, status chips, task rows, and evidence cards.

## Components

### Buttons

- Primary action: muted blue.
- Verified action or state: green only after verification.
- Destructive or rejection action: red.
- Warning action: amber.
- Icon buttons should use familiar icons where possible.

### Task Rows

Must show:

- Title.
- Mandatory or optional marker.
- State.
- Deadline.
- Evidence requirement.
- Current action.

State styling:

- `NOT_STARTED`: neutral.
- `IN_PROGRESS`: focus blue.
- `EVIDENCE_REQUIRED`: amber.
- `UNDER_REVIEW`: amber or muted blue.
- `VERIFIED`: restrained green.
- `REJECTED`: restrained red.

### Evidence Cards

Must show:

- Evidence type.
- Submission time.
- Review status.
- Rejection reason when rejected.
- Privacy-aware preview or file marker.

Evidence previews must not expose private content in shared or public contexts.

### Attendance Display

Attendance should be derived and explanatory:

- `PRESENT`: all mandatory tasks verified.
- `PENDING`: verification still needed.
- `ABSENT`: mandatory work missed.

Never present attendance as a manual button.

### Analytics

Analytics should separate:

- Verified completion.
- Pending review.
- Rejected evidence.
- Missed mandatory work.
- Optional effort.

Charts should use restrained color and clear labels.

### Forest

Forest visuals should be mature and atmospheric:

- Slow growth.
- Subtle details.
- No cartoon reward overload.
- Trees represent verified effort only.

## Accessibility

Requirements:

- WCAG AA contrast minimum.
- Keyboard navigable controls.
- Visible focus states.
- Form labels for inputs.
- Status changes announced where appropriate.
- Color must not be the only state indicator.
- Reduced motion support.

Evidence and image handling:

- Private image previews should include descriptive labels.
- Avoid auto-opening sensitive evidence.

## Motion

Motion should be restrained.

Allowed:

- Short transitions for state changes.
- Focus timer progress.
- Subtle forest growth.
- Loading skeletons.

Avoid:

- Excessive celebratory animation.
- Constant background motion.
- Motion that makes analytics harder to read.

Durations:

- Micro transitions: 120 to 180 ms.
- View transitions: 180 to 240 ms.
- Forest growth: slow and optional.

Respect `prefers-reduced-motion`.

## Content Tone

Tone should be:

- Clear.
- Calm.
- Direct.
- Supportive.
- Evidence-based.

Avoid:

- Shame.
- Hype.
- False certainty.
- Medical claims.
- Overly playful achievement language.


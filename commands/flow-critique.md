---
description: Critique a user flow or journey for clarity, friction, and alignment with user goals
argument-hint: "<flow description or screens> [user goal]"
---

# Flow Critique

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Critique a user flow or journey for clarity, friction, and goal alignment. Evaluate steps, transitions, feedback, and drop-off risks; suggest improvements.

## Trigger

User runs `/flow-critique` or asks to review a user flow, journey, funnel, or onboarding.

## Inputs

Gather the following from the user. If not provided, ask before proceeding:

1. **Flow to critique** — one of:
   - Step-by-step description (e.g. "Sign up → email verify → profile → first action").
   - Screenshots or links for each step.
   - Reference to a flow in ~~design (e.g. Figma frames or prototype).

2. **User goal** — what the user is trying to accomplish (e.g. "Complete first purchase," "Invite a teammate," "Run first report").

3. **Context** (optional) — audience (e.g. first-time vs. power users), platform, and any known pain points or metrics.

## Review Process

Use the **ux-patterns** skill where relevant. Then:

### 1. Clarity of purpose and progress
- Is the purpose of each step clear?
- Is progress through the flow visible (progress indicator, step labels, or breadcrumbs)?
- Are steps named in user language (not internal jargon)?

### 2. Friction and effort
- How many steps and clicks to reach the stated goal? Could any be combined or removed?
- Where does the user have to re-enter information or switch context unnecessarily?
- Are decisions (e.g. choices, form fields) appropriate for the step, or overwhelming?

### 3. Feedback and state
- Does each action give clear feedback (success, error, loading)?
- Are error states helpful (message + next step)?
- Is it clear what to do next at each step?

### 4. Exit and recovery
- Can the user leave and return without losing progress where that’s expected?
- Are exit points (e.g. "Cancel," "Back") clear and consistent?
- Where might users drop off, and why?

### 5. Alignment with goals
- Does the flow order match how users think about the task?
- Is the “happy path” obvious and short?
- Are edge cases (skip, back, error) considered?

## Output Format

### Summary
- One paragraph: how well the flow supports the stated goal and where the biggest risks are.
- Top 3–5 improvements (e.g. "Add progress indicator," "Reduce sign-up to 2 steps," "Clarify error on payment step").

### Step-by-step assessment

| Step | Purpose clear? | Friction / issues | Suggestion |
|------|----------------|-------------------|------------|
| …    | …              | …                 | …          |

### Friction and drop-off risks
- List the main friction points and likely drop-off steps with reasons and fixes.

### Optional: flow sketch
- Suggest a simplified or reordered flow (in text or bullets) if that would help.

## After the critique

Ask: "Would you like a design critique of specific screens in this flow, or an accessibility audit for the key steps?"

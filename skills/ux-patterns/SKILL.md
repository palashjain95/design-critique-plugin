---
name: ux-patterns
description: Apply common patterns, flows, and when to use or avoid them. Use when critiquing flows, choosing controls, or recommending interaction patterns.
---

# UX Patterns Skill

Common UI and interaction patterns: when to use them, when to avoid them, and how they affect clarity and task completion.

## Navigation and Structure

### Global navigation
- **Top nav** — few primary items (5–7); good for app or site sections.
- **Sidebar** — more items, hierarchy; good for dashboards and tools.
- **Bottom nav** — 3–5 items; good for mobile primary destinations.
- **Tabs** — switch context in place (same level of importance); avoid deep nesting.

### Breadcrumbs
- Use when: multi-level hierarchy, user may have arrived deep (e.g. search, link).
- Keep short; last item is current page (often non-clickable).

### Back and exit
- **Back** — return to previous step or list; predictable and visible.
- **Cancel / Close** — exit without saving; use for modals and wizards. Don’t hide the only way out.

## Forms and Input

### Choosing controls
- **2–3 options** — radio or segmented control.
- **4+ options** — dropdown or list; consider search if many.
- **Boolean** — checkbox or toggle; toggle when it’s an immediate state change (e.g. setting).
- **Text** — single line vs. textarea by expected length; use autocomplete where it helps.

### Form flow
- **One column** — easier to scan; two columns only when fields are short and related.
- **Required vs. optional** — mark required; don’t mark every field “required.”
- **Errors** — inline, near the field; message explains what’s wrong and how to fix it.
- **Submit** — one primary button; disable or show loading to prevent double submit.

## Feedback and State

### Loading
- **Skeleton** — when layout is known; preserves perceived structure.
- **Spinner** — when layout or content is unknown; prefer near the content that’s loading.
- **Progress** — for multi-step or long operations; show steps or percent when possible.

### Success and error
- **Success** — brief confirmation (toast or inline); don’t block the next action unless necessary.
- **Error** — clear message and next step; persist until resolved or dismissed.
- **Validation** — validate on blur or submit per product choice; don’t validate on every keystroke for every field.

## Modals and Overlays

### When to use a modal
- Must complete or dismiss before continuing (e.g. confirm delete, critical form).
- Focused task with a clear end (e.g. “Add member,” then close).

### When to avoid
- Long forms or reading — use a full page or sheet instead.
- Non-critical info — use inline or non-modal panel.

### Modal behavior
- Focus trap; Esc and explicit close button; focus return to trigger on close.
- Clear title and one primary action; secondary (e.g. Cancel) visible.

## Onboarding and Flows

### First-time and setup
- **Short** — few steps; defer optional steps when possible.
- **Progress** — show steps or progress so users know how much is left.
- **Skip** — allow skip where it makes sense; don’t force steps that don’t apply.

### Wizards and multi-step
- One main question or task per step.
- Back to edit previous steps without losing data.
- Summary or review step before commit when the stakes are high.

## Lists and Content

### Lists
- **Tables** — comparable data, sortable columns; keep headers visible when scrolling if needed.
- **Cards** — when each item has multiple attributes or actions; consistent card layout.
- **Simple list** — one line per item with one primary action; use for nav or pickers.

### Empty and zero state
- Explain why it’s empty and what to do (e.g. “No projects yet — create one”).
- Don’t leave a blank area with no guidance.

## Anti-Patterns

- **Too many steps** — combine or remove steps when the user could do the task in fewer.
- **Wrong control** — e.g. dropdown for 2 options; checkbox for mutually exclusive choices.
- **Hidden primary action** — main action should be visible and clearly primary.
- **No feedback** — action with no loading or result state.
- **Trap** — flow with no way to cancel or go back.
- **Jargon** — labels and errors in internal language instead of user language.

## Cross-References

- **Flow-critique** — applies these patterns to full flows.
- **Component-audit** — ensures patterns are implemented consistently.
- **Visual-hierarchy** — patterns work best when hierarchy supports the task.

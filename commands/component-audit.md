---
description: Check component consistency, patterns, and reuse against your design system or conventions
argument-hint: "<screens or design file> [design system ref]"
---

# Component Audit

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Audit screens or flows for component consistency and pattern reuse. Compare against the user’s design system or stated conventions; flag one-offs and inconsistencies.

## Trigger

User runs `/component-audit` or asks to audit components, check pattern consistency, or review reuse.

## Inputs

Gather the following from the user. If not provided, ask before proceeding:

1. **Scope** — screenshots, link(s), or design file (e.g. Figma via ~~design). One screen, a flow, or a set of key screens.

2. **Design system or conventions** (optional):
   - Link or reference to docs, Figma library, or tokens.
   - If none: "I’ll audit for internal consistency and common patterns; I can also suggest a small component inventory."

3. **Focus** (optional) — e.g. "buttons and form controls only," "cards and lists," "navigation."

## Audit Process

Use the **design-systems** and **ux-patterns** skills where relevant. Then:

### 1. Component inventory
- List recurring UI elements (buttons, inputs, cards, headings, nav, modals, etc.).
- For each, note: variants seen (e.g. primary/secondary button, filled/outline), and where they appear.

### 2. Consistency check
- Same component type: same styling and behavior (e.g. all primary actions use the same button style)?
- Inconsistencies: e.g. multiple “primary” button styles, different card padding, mixed input heights.
- One-offs: custom-looking elements that could be replaced by a shared component.

### 3. Pattern usage
- Are common patterns used appropriately (e.g. dropdown vs. radio for 2–3 options, tabs for switching context)?
- Are patterns misused (e.g. button that navigates vs. link, card that looks clickable but isn’t)?

### 4. Naming and hierarchy
- Do component roles match their look (e.g. primary vs. secondary actions)?
- Are labels and hierarchy consistent (e.g. section titles, list items)?

### 5. Alignment with design system
- If a system was provided: list deviations (different radii, shadows, typography, spacing).
- If none: summarize the de facto “system” inferred from the screens and suggest 3–5 components to formalize first.

## Output Format

### Summary
- Whether the UI feels consistent or fragmented.
- Top 3–5 component/pattern fixes (e.g. "Unify primary button," "Replace custom select with standard dropdown").

### Component inventory (summary table)

| Component | Variants seen | Consistent? | Notes |
|-----------|----------------|-------------|-------|
| …         | …              | Yes / No    | …     |

### Inconsistencies and one-offs

| Issue | Location / component | Suggestion |
|-------|----------------------|------------|
| …     | …                    | …          |

### Design system alignment
- If system provided: list of deviations and suggested fixes.
- If not: short “inferred system” summary and recommended first components to document.

## After the audit

Ask: "Would you like a design-system-check pass with tokens, or a layout review to tighten spacing and alignment?"

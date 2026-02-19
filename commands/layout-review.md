---
description: Evaluate layout, grid, spacing, alignment, and responsive behavior
argument-hint: "<screenshot or link> [breakpoints]"
---

# Layout Review

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Review layout, grid, spacing, alignment, and responsive behavior of a screen or set of screens. Flag inconsistencies and suggest improvements aligned with common best practices.

## Trigger

User runs `/layout-review` or asks to review layout, grid, spacing, alignment, or responsive design.

## Inputs

Gather the following from the user. If not provided, ask before proceeding:

1. **Design to review** — screenshot(s), link, or description. If multiple breakpoints (e.g. mobile, tablet, desktop), include them or specify which to focus on.

2. **Context** (optional) — product area (e.g. dashboard, marketing, settings), and whether a design system or grid spec already exists.

3. **Breakpoints** (optional) — if known (e.g. 360, 768, 1024, 1280), use them when discussing responsive behavior.

## Review Process

Use the **layout-composition** skill for principles. Then:

### Grid and structure
- Is there a clear grid (columns, gutters, margins)? Is it consistent across the screen or flow?
- Are components and content aligned to the grid, or do elements feel arbitrarily placed?
- Note any misalignment or “almost aligned” areas that could be tightened.

### Spacing and rhythm
- Is spacing consistent (e.g. 4/8px base, or a defined scale)?
- Are vertical and horizontal rhythm consistent within and between sections?
- Are there cramped areas or excessive whitespace that don’t match intent?

### Alignment
- Are text, controls, and cards aligned in a predictable way (e.g. left-aligned text, consistent padding)?
- Are centering and edge alignment used consistently (e.g. hero vs. body)?

### Responsive behavior
- How does the layout adapt across breakpoints? Are key content and actions preserved?
- Are there horizontal scroll, overflow, or readability issues at small widths?
- Are touch targets and spacing adequate on small screens?

### Consistency across screens
- If multiple screens were provided, is layout language consistent (same grid, spacing scale, alignment rules)?

## Output Format

### Summary
- Brief assessment of grid, spacing, and responsiveness.
- Top 2–3 layout changes that would improve clarity or consistency.

### Grid and spacing notes
- Describe the apparent grid (or recommend one) and spacing scale.
- Call out inconsistencies (e.g. "cards use 16px and 24px padding interchangeably").

### Issues and suggestions

| Issue | Location | Severity | Suggestion |
|-------|----------|----------|------------|
| …     | …        | High / Medium / Low | … |

### Responsive summary
- One paragraph on how the layout holds up across breakpoints and any critical fixes.

## After the review

Ask: "Would you like a design-system check to align spacing and grid with tokens, or a full design critique?"

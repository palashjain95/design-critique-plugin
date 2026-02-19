---
name: layout-composition
description: Apply grid, spacing, alignment, and responsive layout best practices. Use when reviewing or defining layout structure and consistency.
---

# Layout & Composition Skill

Guidelines for grid, spacing, alignment, and responsive behavior so layouts feel structured, consistent, and usable across breakpoints.

## Grid

### Purpose
- Align elements to a shared structure so the layout doesn’t feel arbitrary.
- Create predictable columns and gutters for content and components.

### Common patterns
- **12-column grid** — flexible for 2, 3, 4, 6 columns; common for dashboards and marketing.
- **8px base unit** — many systems use 8 (or 4) as the base; margins, padding, and gaps are multiples (8, 16, 24, 32, 48).
- **Consistent gutters** — same gutter between columns at a given breakpoint; often 16–24px.
- **Max width + centering** — long lines of text are hard to read; cap content width (e.g. 720–960px) and center for readability.

### Checklist
- [ ] Is there a defined column count and gutter?
- [ ] Are components and content aligned to the grid (no “almost aligned” elements)?
- [ ] Are margins and padding multiples of a base unit where possible?

## Spacing and Rhythm

### Spacing scale
- Use a scale (e.g. 4, 8, 16, 24, 32, 48, 64) instead of arbitrary values (e.g. 13px, 19px).
- Same “distance meaning” uses the same value (e.g. space inside a card = 16px, between cards = 24px).

### Vertical rhythm
- Consistent spacing between sections (e.g. 24px or 32px).
- Headings and paragraphs: predictable margin above/below (e.g. heading margin-top, paragraph margin-bottom).

### When to tighten vs. loosen
- **Tight**: Related items (label + input, icon + text, list items).
- **Loose**: Between sections, around major CTAs, between unrelated groups.

## Alignment

- **Text**: Prefer left-aligned for body; center only for short lines (e.g. hero, captions) when intentional.
- **Numbers**: Often right-aligned in tables and financial UIs.
- **Controls**: Align form labels and inputs (e.g. label width or left-align both).
- **Cards and lists**: Align edges and baselines so the eye can scan predictably.

## Responsive Behavior

### Breakpoints
- Define breakpoints (e.g. 360, 768, 1024, 1280) and use them consistently.
- Design for small first or define behavior at each breakpoint so nothing is “in between” and broken.

### Key behaviors
- **Stacking**: Single column on small; multi-column where space allows.
- **Touch**: Larger tap targets and spacing on touch devices.
- **Readability**: Line length and font size appropriate per viewport (no tiny text or full-width paragraphs on large screens without a max-width).
- **Navigation**: Collapse to drawer or bottom nav on small screens if needed; keep key actions reachable.

### What to avoid
- Horizontal scroll on viewport (unless it’s a deliberate pattern like a carousel).
- Content that is cut off or unreadable at certain widths.
- Inconsistent breakpoints across the product.

## Consistency Across Screens

- Same layout language in the same product area (e.g. all settings pages use same padding and grid).
- Shared spacing scale and grid so screens feel part of one system.

## Cross-References

- **Design-systems** — tokens for spacing and grid (e.g. space-4, grid-cols-12).
- **Visual-hierarchy** — spacing creates grouping and emphasis.
- **Component-audit** — layout consistency depends on component alignment to grid and spacing.

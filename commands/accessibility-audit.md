---
description: Run an accessibility audit — contrast, focus order, semantics, touch targets, and WCAG-aligned recommendations
argument-hint: "<url or screenshot> [WCAG level]"
---

# Accessibility Audit

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Audit a screen or flow for accessibility. Evaluate contrast, focus order, semantics, touch targets, and key WCAG requirements; produce a prioritized list of issues and fixes.

## Trigger

User runs `/accessibility-audit` or asks for an a11y audit, accessibility check, WCAG review, or contrast/focus review.

## Inputs

Gather the following from the user. If not provided, ask before proceeding:

1. **Target** — URL to a live page, or screenshot(s) plus a short description of interactive elements and structure.

2. **WCAG level** (optional) — aim for **AA** by default; user can specify A or AAA.

3. **Focus areas** (optional) — e.g. "forms only," "keyboard and focus," "color and contrast," "touch targets."

4. **Context** (optional) — platform (web, mobile, embedded) and whether design files (e.g. Figma) are available via ~~design tools.

## Audit Process

Use the **accessibility** skill for WCAG and patterns. Then:

### 1. Color and contrast
- Text vs. background: meet WCAG AA (4.5:1 normal text, 3:1 large text); note AAA where relevant.
- UI components and graphics: 3:1 against adjacent colors.
- Do not rely on color alone for meaning (e.g. required fields, errors, status).
- Flag any low-contrast or color-only indicators with specific locations.

### 2. Focus and keyboard
- Can all interactive elements be reached and operated via keyboard?
- Is focus order logical (especially in modals, dropdowns, and multi-column layouts)?
- Is focus visible (visible focus indicator)?
- Are focus traps and skip links present where needed?

### 3. Semantics and structure
- Headings in a logical order (e.g. one H1, then H2/H3)?
- Lists, landmarks (nav, main, aside), and regions used correctly?
- Buttons vs. links: buttons for actions, links for navigation.
- Form labels, legends, and error messages associated and announced?

### 4. Touch and target size
- Touch targets at least 44×44px (or equivalent) where the design is used on touch devices.
- Adequate spacing between targets to reduce mis-taps.

### 5. Text and readability
- Text can be resized without breaking layout (or note limitations).
- Line length and spacing support readability (reference typography-readability skill if needed).

### 6. Motion and animation
- If there is motion, note whether reduced-motion preferences would be respected (or recommend doing so).

## Output Format

### Summary
- Overall risk level (e.g. critical issues / some issues / minor issues).
- Top 3–5 fixes that would have the largest impact.

### Detailed findings

| Issue | Location | WCAG / criterion | Severity | Recommendation |
|-------|----------|------------------|----------|----------------|
| …     | …        | …                | Critical / High / Medium / Low | … |

Severity:
- **Critical** — blocks core tasks or creates serious barriers (e.g. no focus indicator, unreadable text).
- **High** — major barriers for some users (e.g. failing contrast, wrong semantics).
- **Medium** — clear violations with straightforward fixes.
- **Low** — improvements beyond minimum compliance.

### Contrast notes
- List specific color pairs that fail (and pass) with intended role (e.g. body text, button).

### Recommended next steps
- Re-audit after changes; run automated tools (e.g. axe) for regression.
- Suggest connecting ~~design tools if Figma/specs are available for design-time checks.

## After the audit

Ask: "Would you like me to suggest specific color values for failing contrast, or run a hierarchy or layout review next?"

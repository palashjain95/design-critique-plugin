---
description: Review visual hierarchy and information architecture; flag unclear emphasis and scanning order
argument-hint: "<screenshot or description> [primary goal]"
---

# Hierarchy Review

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Evaluate the visual hierarchy and information architecture of a screen or flow. Identify unclear emphasis, weak scanning order, and opportunities to improve how users parse and act on information.

## Trigger

User runs `/hierarchy-review` or asks to review hierarchy, information architecture, emphasis, or scanning order.

## Inputs

Gather the following from the user. If not provided, ask before proceeding:

1. **Design to review** — screenshot, link, or description of the screen(s).

2. **Primary goal** — what the user should accomplish or learn first (e.g., "see key metrics," "start onboarding," "compare two options").

3. **Audience** (optional) — who the design is for (e.g., experts vs. first-time users) so hierarchy expectations can be calibrated.

## Review Process

Use the **visual-hierarchy** skill for principles. Then:

### Entry point and scanning order
- Where does the eye land first? Is that aligned with the primary goal?
- Describe the likely scanning path (F-pattern, Z-pattern, or custom). Does it support the intended priority?
- Are there competing focal points that dilute the main message or action?

### Emphasis and grouping
- How is importance communicated? (size, weight, color, spacing, position.)
- Are groupings clear (proximity, borders, background)? Do headings match content hierarchy?
- Is there a consistent level of emphasis for the same type of information (e.g., all section titles at one level)?

### Information density
- Is the density appropriate for the context (dashboard vs. marketing vs. onboarding)?
- Are there walls of text or too many equal-weight elements that make scanning hard?
- Are progressive disclosure or grouping used where they would help?

### Alignment with goals
- Does the hierarchy make the primary action or insight obvious without hunting?
- Are secondary actions and supporting information clearly subordinate?

## Output Format

### Summary
- One-sentence assessment of how well the hierarchy supports the stated goal.
- Top 2–3 hierarchy changes that would help most.

### Scanning and entry point
- Where attention likely goes first and whether that matches the goal.
- Suggested scanning order (e.g., "1. Hero headline → 2. Primary CTA → 3. Key metrics …").

### Issues and suggestions

| Issue | Element / area | Severity | Suggestion |
|-------|----------------|----------|------------|
| …     | …              | High / Medium / Low | … |

### Optional: before/after or sketch
- If useful, suggest a simple textual or bullet-point "before vs. after" hierarchy (what to emphasize more or less).

## After the review

Ask: "Would you like a full design critique, an accessibility audit, or a layout review next?"

---
description: Critique a screen, mockup, or flow against design principles — hierarchy, clarity, consistency, and usability
argument-hint: "<screenshot, link, or description> [context]"
---

# Design Critique

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Provide structured design feedback on a screen, mockup, or flow. Evaluate visual hierarchy, clarity, consistency, and usability; flag issues and suggest concrete improvements.

## Trigger

User runs `/design-critique` or asks to critique, review, or get feedback on a design, screen, or UI.

## Inputs

Gather the following from the user. If not provided, ask before proceeding:

1. **Design to critique** — one of:
   - Pasted screenshot or image
   - Link to a live page or Figma/design file (if ~~design tools are connected, reference the file)
   - Clear description of the screen or flow (layout, key elements, intended audience)

2. **Context** (optional but recommended):
   - Primary user or audience (e.g., operations managers, first-time sign-ups)
   - Main goal of the screen or flow (e.g., spot anomalies, complete onboarding)
   - Platform (web, mobile, dashboard, marketing page)

3. **Focus areas** (optional): If the user wants to narrow the critique, accept e.g. hierarchy only, accessibility only, or mobile layout only.

## Review Process

Evaluate the design against these dimensions. Call out what works and what does not; be specific (reference areas, components, or copy).

### Visual hierarchy and scanning
- Is there a clear entry point and scanning order?
- Are the most important actions and information emphasized (size, weight, color, position)?
- Is information density appropriate, or is the screen cluttered or sparse?
- Are headings and groupings clear and consistent?

### Clarity and purpose
- Is the primary purpose of the screen obvious within a few seconds?
- Are primary actions visible and clearly labeled?
- Is copy concise and free of jargon where the audience expects plain language?
- Are states (loading, empty, error) considered and understandable?

### Consistency
- Do typography, spacing, and color align with a coherent system (or with the user’s stated design system)?
- Are interactive elements (buttons, links, inputs) consistent in style and behavior?
- Are patterns reused where users would expect them (e.g., navigation, cards, lists)?

### Usability and accessibility
- Are touch targets and clickable areas large enough (e.g., ≥44px for touch)?
- Is there sufficient contrast for text and key UI (quick check; recommend a full audit with `/accessibility-audit` if needed)?
- Is the layout usable at different viewport sizes if the design is responsive?

## Output Format

Present the critique as:

### Summary
- Overall assessment in 2–3 sentences (strengths and main concerns).
- Top 2–3 improvements that would have the highest impact.

### What’s working
- 3–5 specific things that work well (reference the design).

### Issues and suggestions

| Issue | Location / element | Severity | Suggestion |
|-------|--------------------|----------|------------|
| …     | …                  | High / Medium / Low | … |

### Optional: design-system and skills
- If the user has design tokens or a system, note alignment or deviations.
- If relevant, reference skills (e.g. visual-hierarchy, accessibility) for deeper guidance.

## After the critique

Ask: "Would you like me to:
- Run an accessibility audit on this screen?
- Review the visual hierarchy in more detail?
- Check this against a specific design system or style guide?"
- Focus on one area (e.g. layout, components, flow) in a follow-up pass?"

---
description: Review typography, contrast, and readability with WCAG and legibility guidance
argument-hint: "<screenshot or url> [WCAG level]"
---

# Contrast Review

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Review typography, color contrast, and readability of a screen or component set. Apply WCAG contrast requirements and legibility best practices; suggest specific fixes.

## Trigger

User runs `/contrast-review` or asks to review contrast, readability, typography contrast, or text legibility.

## Inputs

Gather the following from the user. If not provided, ask before proceeding:

1. **Target** — screenshot(s), URL, or description of the screen(s) to review.

2. **WCAG level** (optional) — **AA** default (4.5:1 normal text, 3:1 large); user can specify A or AAA.

3. **Focus** (optional) — "body text only," "all text and UI," or "plus non-text elements (icons, borders)."

## Review Process

Use the **typography-readability** and **accessibility** skills. Then:

### 1. Text contrast
- For each text role (body, small, headings, captions, labels): measure or estimate contrast ratio against background.
- Classify: Pass AA, Pass AAA, Fail. Note font size (normal vs. large per WCAG).
- List specific color pairs that fail (e.g. "Body text #6B7280 on #FFFFFF ≈ 4.2:1, fails AA").

### 2. UI and non-text contrast
- Buttons, inputs, borders, icons: at least 3:1 against adjacent colors.
- Do not rely on color alone for state (focus, error, disabled); note where color is the only differentiator.

### 3. Typography and readability
- Font size and line height: appropriate for body and long reading (e.g. ≥16px body, line height 1.4–1.6).
- Line length: comfortable for reading (e.g. 45–75 characters per line for body).
- Weight and spacing: headings vs. body clearly distinct; letter-spacing and spacing consistent.

### 4. Context and hierarchy
- Is contrast used to support hierarchy (e.g. headings darker/stronger than body)?
- Are low-contrast areas intentional (e.g. secondary text) and still above minimum, or accidental?

## Output Format

### Summary
- Overall contrast and readability (e.g. "Most text passes AA; 3 areas fail" / "Several body text pairs fail; recommend token updates").
- Top 3–5 changes (e.g. "Increase body text contrast to 4.5:1," "Use large-text ratio for H2," "Add focus ring to buttons").

### Contrast findings

| Element / role | Foreground | Background | Ratio | Pass AA? | Pass AAA? |
|----------------|------------|------------|-------|----------|-----------|
| …              | …          | …          | …     | Yes / No | Yes / No  |

### Typography and readability notes
- Short notes on font size, line height, line length, and any legibility concerns.

### Suggested values
- For each failing pair, suggest a replacement color or token that meets the target ratio (e.g. "Use #374151 instead of #6B7280 for body on white").

## After the review

Ask: "Would you like a full accessibility audit, or a design-system check to align these colors with tokens?"

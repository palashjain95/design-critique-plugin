---
description: Compare screens or components to design tokens, typography, and component specs
argument-hint: "<screens or file> [token doc or Figma library]"
---

# Design System Check

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Compare a screen or component set to a design system: tokens (color, spacing, typography), component specs, and naming. Report deviations and suggest corrections.

## Trigger

User runs `/design-system-check` or asks to check tokens, compare to design system, or validate implementation against specs.

## Inputs

Gather the following from the user. If not provided, ask before proceeding:

1. **Design to check** — screenshot(s), link to a live UI, or design file (e.g. Figma via ~~design).

2. **Design system reference** — one of:
   - Link to token doc, style guide, or Figma library.
   - Pasted tokens (colors, spacing, type scale) or component specs.
   - "Use common defaults" — then state you’ll assume a typical 8px grid and a simple type scale and note where the design diverges from that.

3. **Scope** (optional) — "colors and type only," "full tokens," or "components only."

## Check Process

Use the **design-systems** skill. Then:

### 1. Color tokens
- Map used colors to brand/UI palette (primary, secondary, neutrals, semantic).
- List any colors that don’t match a token (hex/code and where they’re used).
- Note contrast for text and interactive elements (reference accessibility if needed).

### 2. Typography
- Type scale: font families, sizes, weights, line heights. Compare to system scale.
- List deviations (e.g. 15px body where system specifies 16px, or ad-hoc weights).

### 3. Spacing and layout
- Spacing scale (e.g. 4, 8, 16, 24, 32). Are padding/margins using scale values or arbitrary values?
- Grid: column count, gutters, margins. Match to system or note differences.

### 4. Components
- For each component type (buttons, inputs, cards, etc.): do size, padding, radius, and shadow match specs?
- List component-level deviations (e.g. "Primary button uses 10px radius; spec says 8px").

### 5. Naming and documentation
- If the system has named tokens (e.g. `primary-500`, `spacing-4`), note where implementation uses different names or hard-coded values.

## Output Format

### Summary
- Overall alignment (e.g. "Mostly aligned with minor deviations" / "Several token and component mismatches").
- Top 3–5 fixes (e.g. "Replace custom grays with neutral tokens," "Use type scale for all headings").

### Token compliance

| Token type | Status | Deviations |
|------------|--------|------------|
| Color      | …      | …          |
| Typography | …      | …          |
| Spacing    | …      | …          |

### Component compliance
- Table or list: component, spec, as implemented, pass/fail.

### Recommended actions
- Prioritized list of changes (replace hard-coded values with tokens, update component variants to match specs).

## After the check

Ask: "Would you like a component audit for consistency across screens, or an accessibility audit to ensure tokens meet contrast requirements?"

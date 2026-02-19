---
name: accessibility
description: Apply WCAG-aligned checks, contrast, focus, semantics, and inclusive patterns. Use when auditing or designing for accessibility and when recommending fixes.
---

# Accessibility Skill

Guidelines for making UI perceivable, operable, and understandable for people with diverse abilities. Align with WCAG 2.x (Level A and AA as a baseline; AAA where specified).

## Core Areas

### 1. Color and contrast (WCAG 1.4.3, 1.4.11)
- **Text**: Normal text ≥ 4.5:1, large text (≥18pt or 14pt bold) ≥ 3:1 for AA. AAA: 7:1 and 4.5:1.
- **UI and graphics**: At least 3:1 against adjacent colors.
- **Don’t rely on color alone** for meaning (required fields, errors, links). Use icon, label, or pattern as well.

### 2. Focus and keyboard (2.1.1, 2.1.2, 2.4.7)
- All interactive elements reachable and operable by keyboard (Tab, Enter, Space, arrows where appropriate).
- Focus order follows visual/logical order; no unexpected jumps (especially in modals, dropdowns, grids).
- Visible focus indicator; don’t remove or reduce it without a replacement.

### 3. Semantics and structure (1.3.1, 2.4.6, 4.1.2)
- Headings in order (one H1, then H2/H3); use for structure, not just styling.
- Landmarks: nav, main, aside, header, footer so assistive tech can jump by region.
- Buttons for actions, links for navigation; use the right element.
- Forms: labels, legends, and errors associated and announced (aria-label, aria-describedby, or visible association).

### 4. Touch and target size (2.5.5)
- Touch targets at least 44×44px (or equivalent) where the UI is used on touch devices.
- Adequate spacing between targets to reduce mis-taps.

### 5. Text and content
- Text can be resized (up to 200%) without breaking layout or losing content.
- No content that flashes more than 3 times per second (seizure risk).
- Provide text alternatives for meaningful images and icons; decorative images can be hidden from assistive tech.

### 6. Motion (2.3.3)
- Respect prefers-reduced-motion: avoid or reduce non-essential motion when the user has set this preference.

## Quick Contrast Reference

| Context | AA | AAA |
|--------|----|-----|
| Normal text | 4.5:1 | 7:1 |
| Large text | 3:1 | 4.5:1 |
| UI components / graphics | 3:1 | 3:1 |

## Focus and Keyboard Patterns

- **Modals**: Trap focus inside until closed; return focus to trigger on close.
- **Dropdowns**: Arrow keys to move, Enter/Space to select; Esc to close.
- **Skip link**: “Skip to main content” at top for keyboard users.
- **Custom controls**: Build on native elements where possible; if custom, expose role, state, and value (ARIA) and keep keyboard behavior predictable.

## Semantic HTML and ARIA

- Prefer native elements (button, a, input, select, etc.) over custom divs with click handlers.
- Use ARIA to fill gaps: aria-label, aria-expanded, aria-current, aria-live for dynamic content.
- Don’t override semantics with ARIA when HTML already provides them (e.g. don’t add role="button" to a button).

## Anti-Patterns

- Low-contrast body text or primary buttons.
- No visible focus indicator or focus trap in modals.
- Headings skipped (e.g. H1 to H4) or used only for visual style.
- Color-only indication of required, error, or selected state.
- Tiny touch targets with no spacing.
- Motion that can’t be turned off for users who need reduced motion.

## Cross-References

- **Typography-readability** — font size, line height, and line length support readability.
- **Contrast-review** command — detailed contrast checks and suggested values.
- **Visual-hierarchy** — clear hierarchy helps everyone, including screen-reader users who navigate by headings and landmarks.

---
name: design-systems
description: Apply tokens, components, consistency, and documentation patterns. Use when checking implementation against a system or when defining or evolving a system.
---

# Design Systems Skill

Guidelines for defining and applying design tokens, component specs, and documentation so products stay consistent and scalable.

## What a Design System Covers

1. **Tokens** — color, spacing, typography, radius, shadow, etc., as named values (e.g. `primary-500`, `spacing-4`).
2. **Components** — buttons, inputs, cards, modals, etc., with variants and usage rules.
3. **Patterns** — when to use which component (e.g. primary button for one main action per section).
4. **Documentation** — how to use tokens and components, with examples and do’s/don’ts.

## Tokens

### Color
- **Semantic names** (e.g. `text-primary`, `bg-surface`, `border-default`) over raw hex in UI.
- **Palette** — primary, secondary, neutrals, semantic (success, warning, error, info).
- **Contrast** — ensure text and UI tokens meet WCAG where required (see accessibility skill).

### Typography
- **Scale** — e.g. 12, 14, 16, 18, 24, 32px with defined line heights and weights.
- **Roles** — caption, body, body-large, heading-sm, heading-md, heading-lg, etc., mapped to the scale.
- **Font family** — primary and secondary (e.g. UI vs. marketing).

### Spacing
- **Scale** — e.g. 4, 8, 16, 24, 32, 48, 64 (often 4 or 8 base).
- **Usage** — padding, margin, gap; prefer token names (e.g. `space-4`) in specs and code.

### Other
- **Radius** — small, medium, large (e.g. 4, 8, 16px) for buttons, cards, inputs.
- **Shadow** — elevation levels (e.g. none, sm, md, lg) for cards and modals.
- **Motion** — duration and easing for transitions (and respect reduced-motion).

## Components

### Spec per component
- **Variants** — e.g. button: primary, secondary, ghost, danger; size: sm, md, lg.
- **Props** — label, icon, disabled, loading; what’s required vs. optional.
- **States** — default, hover, focus, active, disabled, error.
- **Layout** — padding, min height, icon + text spacing.
- **Accessibility** — keyboard, focus, ARIA where needed.

### Consistency rules
- One primary button style for the main action in a section.
- Same input height and padding across forms.
- Cards use the same padding and radius unless a variant is defined.

## Documentation

- **When to use** — e.g. “Use primary button for the single main action; use secondary for less emphasis.”
- **When not to use** — e.g. “Don’t use primary button for destructive actions; use danger.”
- **Examples** — visual examples and code snippets.
- **Changelog** — when tokens or components change, note it so teams can update.

## Checking Against a System

- **Colors** — every color in the UI maps to a token; no one-off hex (unless documented exception).
- **Type** — all text uses the type scale and roles; no ad-hoc sizes or weights.
- **Spacing** — padding and margins use the spacing scale.
- **Components** — UI uses defined components and variants; no “almost but not quite” custom builds without a reason.

## Cross-References

- **Component-audit** — finds deviations and one-offs in implemented UI.
- **Accessibility** — tokens (especially color and type) must support contrast and readability.
- **Layout-composition** — grid and spacing tokens underpin layout consistency.

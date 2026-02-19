# Design Critique Plugin

A design-critique plugin for [Cowork](https://claude.com/product/cowork), Anthropic's agentic desktop application — it also works in Claude Code. Get structured feedback on UI/UX: visual hierarchy, accessibility, layout, component consistency, design-system alignment, and user flows.

## Installation

```bash
claude plugins add knowledge-work-plugins/design-critique
```

## Commands

| Command | Description |
|---|---|
| `/design-critique` | Critique a screen, mockup, or flow against design principles — hierarchy, clarity, consistency, and usability |
| `/hierarchy-review` | Review visual hierarchy and information architecture; flag unclear emphasis and scanning order |
| `/accessibility-audit` | Run an accessibility audit — contrast, focus order, semantics, touch targets, and WCAG-aligned recommendations |
| `/layout-review` | Evaluate layout, grid, spacing, alignment, and responsive behavior |
| `/component-audit` | Check component consistency, patterns, and reuse against your design system or conventions |
| `/design-system-check` | Compare screens or components to design tokens, typography, and component specs |
| `/flow-critique` | Critique a user flow or journey for clarity, friction, and alignment with user goals |
| `/contrast-review` | Review typography, contrast, and readability with WCAG and legibility guidance |

## Skills

| Skill | Description |
|---|---|
| `visual-hierarchy` | Hierarchy principles, scanning patterns, emphasis, and information density |
| `accessibility` | WCAG-aligned checks, contrast, focus, semantics, and inclusive patterns |
| `layout-composition` | Grid, spacing, alignment, and responsive layout best practices |
| `design-systems` | Tokens, components, consistency, and documentation patterns |
| `ux-patterns` | Common patterns, flows, and when to apply or avoid them |
| `typography-readability` | Type scale, line length, contrast, and readability guidelines |

## Example Workflows

### Critiquing a Screen

```
> /design-critique
[Paste or attach a screenshot or describe the screen]
Context: Dashboard for operations managers; primary goal is to spot anomalies quickly
```

Claude will return a structured critique covering hierarchy, clarity, key actions, consistency, and concrete improvement suggestions.

### Running an Accessibility Audit

```
> /accessibility-audit
[URL or screenshot of the screen]
Level: AA
Focus: Forms and interactive elements
```

Claude will produce an audit with contrast checks, focus order, semantics, touch targets, and a prioritized fix list.

### Reviewing a User Flow

```
> /flow-critique
Flow: Sign-up → onboarding → first key action
[Describe or link each step]
```

Claude will evaluate the flow for clarity, friction, and alignment with user goals and suggest refinements.

## Configuration

Configure design-system references, brand tokens, or accessibility targets in a local settings file so commands like `/design-system-check` and `/accessibility-audit` can apply your standards automatically.

## MCP Integrations

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](CONNECTORS.md).

This plugin works with the following MCP servers:

- **Slack** — Share critiques, audits, and reports with your team
- **Figma** — Pull design files and screens for critique
- **Canva** — Access design assets for review
- **Notion** — Store design guidelines, audit results, and critique notes
- **Amplitude** — Cross-reference design decisions with usage and funnel data

---
name: visual-hierarchy
description: Apply hierarchy principles, scanning patterns, emphasis, and information density. Use when critiquing or improving how users parse and act on information in a screen or flow.
---

# Visual Hierarchy Skill

Frameworks for evaluating and improving visual hierarchy and information architecture so users can quickly see what matters and what to do next.

## Why Hierarchy Matters

- Users scan; they don’t read every word. Hierarchy creates a clear path: what to see first, second, third.
- Emphasis (size, weight, color, position) signals importance. Inconsistent emphasis confuses and slows users.
- Information density should match context: dashboards can be dense; onboarding and marketing often benefit from fewer, clearer focal points.

## Core Principles

### 1. Single primary focal point
- One clear “hero” per screen or section: main headline, primary action, or key metric.
- Avoid multiple elements competing for “most important” (e.g. two same-size CTAs, or headline vs. graphic with equal weight).

### 2. Clear scanning order
- Common patterns: F-pattern (top-left emphasis, horizontal then vertical), Z-pattern (top → diagonal → bottom). Use them intentionally.
- Order should support the user’s goal (e.g. “see status first, then act” vs. “read value prop, then sign up”).

### 3. Grouping and proximity
- Related items are closer; unrelated items are separated. Use spacing, borders, or background to define groups.
- Headings and labels should sit with the content they describe (proximity and alignment).

### 4. Consistent emphasis levels
- Establish 2–4 levels (e.g. page title, section title, body, caption). Use the same treatment for the same level across the product.
- Don’t overuse bold or large type; reserve them for true emphasis.

### 5. Information density
- Dense UIs (dashboards, tables): hierarchy is critical so key metrics and actions stand out.
- Light UIs (landing, onboarding): fewer elements, each with a clear role. Avoid filler that dilutes the main message.

## Emphasis Tools (from strongest to subtlest)

| Tool | Use for | Caution |
|------|---------|--------|
| Size | Primary headings, key numbers, main CTA | Too many sizes → noise |
| Weight | Headings, labels, key phrases | Don’t bold everything |
| Color | Primary actions, status, links | Ensure contrast and don’t rely on color alone |
| Position | Top/left often first; center for hero | Be consistent with layout language |
| Whitespace | Isolation = importance | Don’t over-isolate; groups need breathing room |
| Contrast | Dark on light, or accent on neutral | Keep contrast accessible (see accessibility skill) |

## Hierarchy Anti-Patterns

- **Everything the same weight** — no clear entry point or order.
- **Too many focal points** — multiple “hero” elements or CTAs.
- **Buried primary action** — main CTA small, low, or visually weak.
- **Inconsistent levels** — same type of content styled differently in different places.
- **Dense blocks with no structure** — long copy or data with no headings or grouping.
- **Orphan labels** — labels far from the content they describe.

## Checklist for Critique

- [ ] Is there one clear “first thing” the user should see or do?
- [ ] Does the scanning order match the user’s likely goal?
- [ ] Are related items grouped and unrelated items separated?
- [ ] Are emphasis levels consistent (same level = same treatment)?
- [ ] Is density appropriate for the context (dashboard vs. marketing vs. form)?
- [ ] Are primary actions and key information easy to find without hunting?

## Cross-References

- **Accessibility** — contrast and focus order affect hierarchy and scanning.
- **Typography-readability** — type scale and weight are key hierarchy tools.
- **Layout-composition** — grid and spacing create structure and grouping.

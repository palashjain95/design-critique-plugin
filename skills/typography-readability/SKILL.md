---
name: typography-readability
description: Apply type scale, line length, contrast, and readability guidelines. Use when reviewing or defining typography and text legibility.
---

# Typography & Readability Skill

Guidelines for type scale, line length, spacing, and contrast so text is legible and hierarchy is clear.

## Type Scale

### Consistent scale
- Use a scale (e.g. 12, 14, 16, 18, 20, 24, 30, 36) instead of ad-hoc sizes.
- Map roles: caption (12), body (14–16), body-large (18), heading-sm/md/lg (e.g. 18, 24, 32).
- Limit number of sizes in one screen (e.g. 3–5) so hierarchy is clear.

### Body text
- **Minimum size** — 16px for body on the web to support readability and zoom; 14px acceptable for secondary text or dense UIs if contrast is strong.
- **Line height** — 1.4–1.6 for body; 1.2–1.4 for headings.
- **Weight** — regular for body; medium or semibold for emphasis; reserve bold for strong emphasis so it stays effective.

## Line Length

- **Optimal** — ~45–75 characters per line for long-form reading; ~50–60 is often cited.
- **Short lines** — captions, labels, buttons: can be shorter; avoid single words on a line when possible (hyphenate or adjust width).
- **Long lines** — cap width for main content (e.g. max-width 65ch or 720px) and center or align consistently.

## Spacing

- **Paragraph margin** — space between paragraphs (e.g. 1em or 16px) so blocks don’t merge.
- **Heading margin** — more space above than below so the heading ties to the following content.
- **List spacing** — consistent space between list items; slightly tighter than paragraph spacing.

## Contrast and Color

- **WCAG** — body text at least 4.5:1 (AA), 7:1 for AAA; large text 3:1 (AA).
- **Secondary text** — can be lighter but still above minimum (e.g. 4.5:1 or higher) unless it’s truly supplementary.
- **Backgrounds** — avoid very low contrast (e.g. light gray on white) for any text users must read.

## Hierarchy with Type

- **Size** — primary headings larger than secondary; body distinct from captions.
- **Weight** — headings often semibold or bold; body regular; use medium for light emphasis.
- **Color** — headings can match body or be darker; secondary text lighter.
- **Consistency** — same “level” (e.g. all section titles) uses the same size, weight, and color across the product.

## Readability Checklist

- [ ] Body text at least 16px (or 14px with strong contrast and short length).
- [ ] Line height 1.4–1.6 for body.
- [ ] Line length 45–75 characters for long copy.
- [ ] Contrast meets WCAG AA for all meaningful text.
- [ ] Type scale is limited and consistent (no one-off sizes).
- [ ] Paragraph and heading spacing create clear blocks.

## Anti-Patterns

- Body text below 14px or low contrast.
- Line length over ~90 characters for main content.
- Too many font sizes or weights on one screen.
- Centered long paragraphs (harder to read).
- All caps or excessive bold for long passages.

## Cross-References

- **Accessibility** — contrast and text resize requirements.
- **Visual-hierarchy** — type is a primary tool for hierarchy.
- **Design-systems** — typography tokens (size, weight, line height) belong in the system.

---
name: design
description: >-
  Direct visual design, color systems, typography, layout craft, design tokens, and visual critique for web apps, mobile apps, marketing sites, and UI mockups. Use when creating new interfaces, establishing a visual direction or palette, refining layout hierarchy, generating design tokens, or reviewing rendered UI quality. Do not use for backend-only work or pure behavioral UX architecture without visual execution.
---

# Design user interfaces

Design interfaces with a clear point of view, scene-derived color, strong typographic hierarchy, and tight structural alignment. Preserve an existing project's design system and tokens when present; apply the full brief and palette workflow when creating a new visual direction.

## Write a brief first

Unless the prompt already supplies a detailed design system or an established codebase stylesheet to match, write a short design brief before choosing final hex values or writing UI markup. Present the brief to the user as part of the deliverable, not hidden scratch work:

- **Mood candidates**: 3 to 5 physical conditions or registers that plausibly fit the product, mixing obvious and less-obvious options (omit this line if the user already named a brand direction).
- **Mood chosen**: one committed mood from the list, plus one sentence explaining why it is not your first instinct. Picking a mood other than the first instinct, even at random from the candidates, prevents designs from regressing to predictable defaults.
- **Palette**: 5 to 6 hex values with roles, every color derived from a specific physical object in that scene.
- **Type**: font family, weights, and size scale.
- **Direction**: one sentence describing the final visual direction.

When a prompt is vague and has no existing visual context, focus on one self-contained deliverable executed with craft rather than a sprawling generic layout.

## Build a scene-derived color system

Default to light mode unless the user asks for dark mode or the chosen mood requires a dark ground.

1. Commit to a physical mood word or register before picking any hex values (for example: sun-bleached, overcast, inky, mineral, botanical, maritime, bookish, subterranean, foggy, tropical, alpine, arid, industrial, chapel, candlelit, chalky, rusted, tidal, pastoral, nocturnal, brutalist, gallery, editorial, signage, highlighter, phosphor, terminal, vehicle dashboard, or hypertext).
2. Derive every color role from a concrete object in that scene (for example, "mineral" maps to limestone dust, weathered slate, and oxidized copper; "bookish" maps to plaster, oak pew, ink, and candle flame). If you cannot name an object in the scene for a color role, replace it.
3. Spend color deliberately: one intense, well-placed color moment carries more weight than five competing accents.
4. Read [palettes and mobile chrome](references/palettes-and-chrome.md) when choosing a background and accent pairing or checking combinations to avoid.

### Choose neutrals deliberately

- **Pure white (`#FFFFFF`)**: use as the everyday light-mode ground for SaaS dashboards, product pages, documentation, marketing sites, landing pages, and mobile apps. It is the standard default, not a stark or brutalist exception. Default to `#FFFFFF` whenever the accent is high-chroma, the layout is typographic, or the mood does not require a tinted ground.
- **Off-white (cream, ivory, beige, bone)**: reserve for moods that justify a tinted ground, such as sun-bleached, candlelit, pastoral, bookish, or vintage. Do not use off-white as a generic neutral.
- **Grays**: derive grays from the scene (mineral to slate, maritime to fog, rusted to graphite) or keep them strictly neutral (`#EEEEEE`, `#CCCCCC`, `#888888`, `#444444`). Tinted gray without a scene reason reads as indecision.
- **Darks**: use pure black (`#000000`) when the accent is high-chroma, the user requests it, or the mood is inky, nocturnal, or subterranean. Otherwise tint darks toward the mood, such as warm charcoal for candlelit or graphite for maritime.

### Add secondary accents sparingly

Add secondary accents only when mood or function calls for them: categorizing items, data visualization, semantic states (success, warning, error, info), or a playful brand. Pull secondary accents from the same physical scene so the palette reads as one system. Keep a single primary accent anchoring the interface, keep overall saturation conservative, and reduce other decorative flourishes whenever multiple colors are active.

## Minimalism, hierarchy, and register

- **Default to removal**: use fewer elements and stronger visual ideas. When deciding whether to add or remove a visual element, remove it. Treat white space as an intentional feature, not wasted room.
- **Keep a warm human touch**: even strict minimal layouts should feel inviting and alive, not sterile.
- **Vary spacing deliberately**: tighten spacing to group related elements and open generous space around hero or focal sections.
- **Favor asymmetry and scale contrast**: pair large display type with small muted metadata instead of falling into uniform grid-like sameness.
- **Use surfaces before cards**: let content sit directly on the page or section surface rather than boxing every group in a bordered card.
- **Skip dated excess**: avoid stacked late-2010s gradients and heavy drop shadows. If the user explicitly asks for them, keep them restrained so elements do not compete.

Match the visual register to the user's goal:

- **Product and usability**: optimize for clarity, scannability, and effortless task completion.
- **Marketing, portfolio, and visual exploration**: optimize for a distinctive point of view and memorability.
- **Playful register**: make this the first choice for consumer apps, expressive marketing, or briefs asking for fun, bold, or energetic work. Useful devices include accent duos or trios, tilted or sticker-style elements, offset shadows, hand-drawn marks (confetti, squiggles, zigzags), characterful wordmarks or mascots, and quippy copy. Pick 1 or 2 touches that fit the brand instead of stacking all of them.
- **Multiple directions**: when asked for more than one design direction, make each option tangibly distinct in mood, typography, layout rhythm, and color personality rather than minor swaps of the same template.

## Typography and legibility

- **Use Swiss editorial print hierarchy**: maximize contrast between heavy display typography and light or regular labels.
- **Tune tracking by scale**: tighten letter-spacing slightly on large display headings; use zero or open letter-spacing on small caps and micro labels.
- **Verify available fonts first**: confirm which font families, weights, and styles are loaded or installed in the project or target environment before styling. Prefer already-loaded fonts unless the brief calls for a new typeface.
- **Use explicit units**: use `px` for font sizes, `em` for letter-spacing (unless an existing project uses another convention), and `px` or clean non-subpixel relative values for line-height.
- **Protect contrast**: contrast is non-negotiable. Use muted colors and reduced opacity sparingly, and test whether text reads at a glance without squinting. Use higher contrast on text under `16px`. Style and legibility must never conflict.
- **Avoid tiny text**: avoid font sizes at `12px` or smaller except in dense productivity tools or deliberate all-caps stylistic labels.

## Structural craft and design tokens

### Align vertical lanes in repeated rows

Across repeated rows (lists, tables, layer trees, navigation items), place icons, status indicators, and trailing actions inside fixed-width slots with `flex-shrink: 0`, even when a slot is empty in some rows. Do not rely on `gap` alone to align columns across rows with varying content.

**BAD**

```html
<div style="display: flex; align-items: center; gap: 12px;">
  <span><!-- variable-width icon or omitted when empty --></span>
  <span>Billing</span>
</div>
```

**GOOD**

```html
<div style="display: flex; align-items: center; gap: 12px;">
  <span style="width: 20px; flex-shrink: 0; display: flex; justify-content: center;">
    <!-- SVG icon, or empty reserved lane -->
  </span>
  <span style="flex: 1;">Billing</span>
  <span style="width: 32px; flex-shrink: 0; text-align: right;">14</span>
</div>
```

After building 3 or more repeated rows, visually trace vertical lines down icons and trailing controls to verify they align.

### Keep icons, placeholders, and device chrome clean

- **No emojis as UI icons**: use clean SVG icons (which can inherit design tokens through `fill` and `stroke` CSS variables) or the project's icon library.
- **Realistic placeholder content**: use domain-appropriate copy and clean visual placeholders (solid fills or simple SVG shapes) instead of lorem ipsum or unrequested generated imagery.
- **Standard frame defaults**: when dimensions are not specified, start from `1440x900px` for desktop, `768x1024px` for tablet, and `390x844px` for mobile. Treat default heights as above-the-fold guides, not rigid boxes.
- **Mobile status bar**: start mobile mockups with an accurate status bar unless OS chrome is intentionally hidden (video players, camera UI, full-bleed splash screens). Do not hand-draw status bar icons; copy the paste-ready iOS status bar from [palettes and mobile chrome](references/palettes-and-chrome.md) and change only the color.
- **Code handoff accuracy**: when translating an existing visual design file into code, inspect exact computed styles, tokens, and assets rather than estimating sizes or colors from screenshots. Use screenshots only to verify rendered output.

### Structure design tokens

Reuse existing project tokens through CSS custom properties (such as `color: var(--color-primary)`) before adding new ones. When defining a new token set, follow Tailwind v4 CSS custom property namespaces and cover every core namespace so the foundation stays consistent:

| Namespace | Purpose | Ordering |
| --- | --- | --- |
| `--color-*` | Text, surface, border, and accent colors | Semantic roles first, then palette (neutral, primary, secondary, accent) |
| `--breakpoint-*` | Responsive viewport widths | Smallest first |
| `--spacing-*` | Padding, gaps, widths, and heights | Smallest first |
| `--container-*` | Named container widths and heights | Smallest first |
| `--opacity-*` | Opacity percentages (for example `40%`) | Smallest first |
| `--font-*` | Font family stacks | Primary to display/mono |
| `--font-weight-*` | Numeric font weights | Lightest to heaviest |
| `--text-*` | Font sizes | Smallest first |
| `--tracking-*` | Letter-spacing (prefer `em`) | Tightest to widest |
| `--leading-*` | Line-height (prefer `px`) | Smallest first |
| `--radius-*` | Corner radii | Smallest first |

Derive translucent tints from color tokens with `color-mix()` instead of hard-coding separate alpha hex values:

```css
background-color: color-mix(in srgb, var(--color-primary) 40%, transparent);
border-color: color-mix(in srgb, var(--color-primary) var(--opacity-muted), transparent);
```

## Visual critique loop

Build incrementally one meaningful section at a time. After completing each section, inspect the rendered result visually (screenshot or live preview) and evaluate all 6 checkpoints, summarizing them in a one-line verdict before moving on:

1. **Spacing**: check for uneven gaps, cramped groups, unintentionally empty areas, and clear visual rhythm.
2. **Typography**: check for unreadable sizes, poor line-height, or weak hierarchy across display, body, and caption text.
3. **Contrast**: check for low-contrast text, controls blending into their surface, or flat color usage.
4. **Alignment**: check for elements missing shared vertical or horizontal lanes, and verify icons and trailing actions align across repeated rows.
5. **Container and viewport fit**: check for clipping at container, frame, or viewport edges. Switch fixed heights to intrinsic sizing (`height: fit-content` or normal document flow) instead of guessing a larger fixed pixel height.
6. **Repetition**: check for monotonous grid-like sameness and vary scale, weight, or spacing where hierarchy needs sharper contrast.

Fix defects with targeted edits. Do not delete the entire layout and start over unless there is no viable recovery path.

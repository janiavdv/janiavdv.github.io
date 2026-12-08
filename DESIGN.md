---
name: Jania Vandevoorde — Personal Site
description: A minimalist, single-column CS/ML portfolio on unmodified daisyUI cupcake (light) and dracula (dark) themes, set in Inter.
colors:
  cupcake-pink: "oklch(78.94% 0.101 356.3)"
  dracula-violet: "oklch(74.2% 0.149 301.88)"
  marigold-light: "oklch(79.38% 0.146 78.62)"
  marigold-dark: "oklch(83.39% 0.124 66.56)"
  paper-cream: "oklch(97.79% 0.004 56.38)"
  card-cream: "oklch(93.98% 0.008 61.45)"
  hairline-cream: "oklch(91.59% 0.007 53.44)"
  ink-plum: "oklch(23.57% 0.066 313.19)"
  void-navy: "oklch(28.82% 0.022 277.51)"
  hairline-navy: "oklch(24.79% 0.019 277.51)"
typography:
  display:
    fontFamily: "'Inter Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "2.25rem"
    fontWeight: 600
    letterSpacing: "-0.025em"
  title:
    fontFamily: "'Inter Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 500
  body:
    fontFamily: "'Inter Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.625
  eyebrow:
    fontFamily: "'Inter Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    letterSpacing: "0.1em"
  label:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: "0.75rem"
rounded:
  sm: "0.375rem"
  full: "9999px"
---

# Design System: Jania Vandevoorde — Personal Site

## Overview

**North star: "Quiet and legible."** One narrow column, plenty of whitespace, hairline dividers, and pink used sparingly. Content carries the page; chrome stays out of the way. The site runs on daisyUI's stock `cupcake` (light) and `dracula` (dark) themes with no color overrides.

**Key characteristics:**
- Single column, `max-w-3xl`, left-aligned, `px-6`
- Rows separated by hairlines (`divide-base-300`), not cards
- No resting shadows, no hover scale or lift; hover only shifts color
- Inter for text, monospace for dates
- Pink (`secondary`) is a small accent, not a fill

## Colors

Use daisyUI tokens only: `base-100` (page), `base-200`/`base-300` (rare surfaces, hairlines), `base-content` at `/60`, `/70`, `/80` opacity for text hierarchy, and `secondary` for the accent. `accent` (marigold) and `primary` are not used. The one exception to the token rule is the per-language dot palette in `src/data/tagStyles.ts`.

- **Text hierarchy:** primary text is full `base-content`; supporting text `/80`; metadata (company, dates, tags, footer) `/60`–`/70`.
- **Secondary (pink / violet):** underline accents (`decoration-secondary decoration-2`), hover color on links, skill-bar fill, focus rings.
- **Do not** put body text on a secondary fill. If a fill is ever needed, use `text-ink` (`#291334`) for contrast in both themes.

## Typography

- **Font:** Inter Variable, bundled via `@fontsource-variable/inter` and set as Tailwind's `sans`.
- **Page title / name:** `text-3xl md:text-4xl font-semibold tracking-tight`.
- **Section eyebrow:** `text-xs font-semibold uppercase tracking-widest text-base-content/60`. Used instead of large section headings.
- **Row title:** `text-base font-medium`.
- **Body / descriptions:** `text-sm` to `text-base`, `text-base-content/70`–`/80`.
- **Dates:** `font-mono text-xs text-base-content/60`, right-aligned on the title row.

## Layout

- Page container: `max-w-3xl w-full mx-auto px-6`, nav and content share the same width.
- Sections: `pb-14` between sections; no section borders.
- Lists (experience, projects, education, resume): `divide-y divide-base-300`, each row `py-4`/`py-5`.
- Mobile: same single column; title and date wrap naturally. No horizontal scroll.

## Components

### Links
- Quiet text links: `text-sm text-base-content/70 hover:text-secondary`. Arrow suffix (`→`, `↗`) signals navigation or external links.
- Emphasized inline link (e.g. "Outside work", 404 "Go home"): `underline underline-offset-4 decoration-secondary decoration-2`.
- External arrow `↗` goes on the thing that actually links: the **company name** on experiences, the **title** on projects.

### Navigation
- Sticky `bg-base-100`, text links (`text-sm tracking-wide`), pink underline on hover. Icons are `size-5`, theme toggle is `toggle-sm`. Mobile menu is a flat panel with a bottom hairline, no shadow.

### Rows (home, projects, resume)
- Title left, date right (mono). Company or subtitle beneath in `/60`. Description in `/70`. No hover effects beyond link color.

### Tags
- Plain text with a leading `h-1.5 w-1.5` language dot (`getTagStyle`). No pill, border, or shadow.

### Skill bar
- Five thin segments (`h-1`), filled segments `bg-secondary`, empty `bg-base-300`.

### Outside work modal
- Flat panel (`bg-base-100`, hairline border, no shadow), eyebrow section labels, hairline dividers between sections, links as underlined text.

### Tooltip (courses)
- Dark panel that opens **downward** from the info icon so it is never clipped at the top of the page.

## Do's and Don'ts

### Do
- Keep new surfaces flat; separate content with hairlines and whitespace.
- Use `secondary` for accents and hover, at small scale.
- Render dates in mono.
- Use daisyUI tokens and opacity steps for color, not hex values.
- Run `npm run build` before opening a PR.

### Don't
- Don't add cards, resting shadows, hover lift, or scale transforms.
- Don't fill buttons or chips with pink; prefer text links.
- Don't introduce `primary` or `accent` as active colors.
- Don't add decorative motion or floating elements.
- Don't link a role title to the company site; link the company name.

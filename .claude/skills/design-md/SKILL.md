---
name: design-md
description: Library of 134 DESIGN.md design systems (colors, type, spacing, components) analyzed from real sites such as Apple, Stripe, Linear, Airbnb, Notion, Vercel, Claude. Use when building or restyling UI "like <site>", picking a visual direction, or adding a DESIGN.md to a project.
---

# DESIGN.md library

Plain-markdown design systems an agent reads to produce consistent UI. Source: VoltAgent/awesome-design-md (MIT, see `library/LICENSE`; files whose front matter names a getdesign.md license are also under that license).

## Find one

- `INDEX.md` (next to this file) lists every entry with a one-line style summary.
- Each system is `library/<name>/DESIGN.md`, e.g. `library/stripe/DESIGN.md`.
- The user names a site: open that entry. They describe a mood ("warm editorial", "dark dev tool"): grep `INDEX.md` and offer two or three matches.

## Use one

1. Read the chosen `DESIGN.md` in full before writing UI code: tokens (colors, typography, spacing, radius), components, and do/don't rules.
2. If the project should keep this look, copy the file to the project root as `DESIGN.md` (ask first if one already exists) and follow it on later UI work.
3. Use the tokens and rules as written; map named fonts to the listed fallbacks when the brand font is not available.

## Limits

These describe other companies' visual languages. Use them as style direction for the user's own product. Do not reproduce a brand's logo, name or wordmark, or build pages meant to pass as that company's site.

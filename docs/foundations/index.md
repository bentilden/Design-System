---
title: Foundations
type: foundation
status: draft
source_of_truth: observed production code
audience:
  - design
  - development
source:
  - bentilden.com/frontend/src/css/bentilden.css
  - bentilden.com/frontend/src/css/elements/type.css
  - bentilden.com/frontend/src/css/elements/grid.css
owner: Documentation owner
created: 2026-06-06
last_reviewed: 2026-06-06
review_status: needs audit
---

# Foundations

Foundations describe the smallest reusable decisions in the system: color, typography, spacing, and layout.

The current site is not a large tokenized product interface. It is closer to an editorial system with a handful of reliable ingredients:

- The current local [Neutral palette and border roles](color.md), with Neutral 300 as the standard component border/divider and Neutral 200 for subtle separators.
- Link and underline states for compact navigation, using the current palette; the old orange mobile-overlay treatment is superseded.
- Helvetica Now families for text, display, and microcopy.
- A responsive 4/8/12 column grid with fixed maximum widths.
- Generous vertical rhythm around article content.
- Tailwind 4 CSS-first theme tokens declared in `src/bentilden.css`.

Use these pages as the baseline before creating new components.

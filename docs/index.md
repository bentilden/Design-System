---
title: Home
type: index
status: draft
source_of_truth: documentation
audience:
  - design
  - development
  - content
owner: Documentation owner
created: 2026-06-06
last_reviewed: 2026-06-06
review_status: needs audit
---

# Interface Field Guide

A working reference for site patterns, components, content models, and front-end conventions.

This field guide documents the visual language, reusable patterns, and front-end conventions emerging from `bentilden.com`.

The current website is a Craft CMS site rendered with Twig templates and styled with Tailwind CSS. The design language is editorial, image-forward, and restrained: large expressive titles, compact uppercase metadata, Slate neutrals, quiet interaction states, and flexible image presentation for photography, cooking, design, and blog content.

Local website trial, 2026-10-18: the site now previews [Neutral instead of Slate](foundations/color.md). The same shade levels and layouts remain. Older dated component observations describe their earlier Slate revisions; the documentation theme itself is unchanged.

## What This System Covers

- Foundations: color, typography, spacing, and responsive layout.
- Components: buttons, navigation, article structure, matrix blocks, galleries, recipes, and forms.
- Patterns: Areas of Interest, photography, stream pages, and image-heavy storytelling.
- Content model: Craft structure, assets, media metadata, and authoring standards.
- Accessibility and operations: rendered behavior, content QA, and source references from the current site.

## Source Context

The first pass is based on these source files:

| Area | Source |
| --- | --- |
| Tailwind theme and source detection | `bentilden.com/frontend/src/css/bentilden.css` |
| Typefaces | `bentilden.com/frontend/src/css/elements/type.css` |
| Authored drop cap | `bentilden.com/templates/_matrix/text.twig` |
| Grid utilities | `bentilden.com/frontend/src/css/elements/grid.css` |
| Button utility | `bentilden.com/frontend/src/css/components/button.css` |
| Site and recipe component CSS | `bentilden.com/frontend/src/css/components/site.css` |
| Global layout | `bentilden.com/templates/_layout.twig` |
| Article layout | `bentilden.com/templates/_entry-content/default.twig` |
| Matrix content blocks | `bentilden.com/templates/_matrix/*.twig` |
| Asset and authoring standards | `bentilden.com/docs/assets.md`, `bentilden.com/docs/craft-authoring-standards.md` |
| Content QA | `bentilden.com/scripts/qa/content-qa.php` |

## Operating Principles

1. Document what exists before inventing what is missing.
2. Implement new styling with inline Tailwind utilities.
3. Implement new behavior with Alpine.js; ask the site owner before making an exception to either implementation rule. Existing `bt-*` classes remain documented as current source, not a recommendation to add more. See [Contributing](contributing.md#frontend-implementation-rule) for the rule accepted on 2026-09-28.
4. Keep the system editorial first: content and images should lead, interface chrome should recede.
5. Treat accessibility and responsive behavior as part of the component, not an afterthought.

Commit record, 2026-10-18: CMS-managed Lucide identities, topic-layout previews, restored entry-specific title/date placement, between-post dividers, owner template refinements, and the Neutral palette trial are committed locally in `bentilden.com` at `4a339ef` and `bentilden.com-css` at `76ec360`. Dated verification notes that describe uncommitted source refer to the checkout at test time. No push or deployment was performed; CMS content selections and navigation links remain database values.

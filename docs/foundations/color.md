---
title: Color
type: foundation
status: observed
source_of_truth: observed dev code
audience:
  - design
  - development
source:
  - bentilden.com/templates/_components/segmented-control.twig
  - bentilden.com/templates/_components/recipe-info.twig
  - bentilden.com/templates/_entry-content/recipe/page.twig
  - bentilden.com/templates/_layout.twig
  - bentilden.com/templates/_components/topic-identity.twig
  - bentilden.com/templates/_matrix/text.twig
  - bentilden.com/templates/_components/global-header-nav-primary.twig
  - bentilden.com/templates/_components/global-header-nav-mobile.twig
  - bentilden.com/frontend/src/css/bentilden.css
  - bentilden.com/frontend/src/js/maps/places-map-style.js
  - bentilden.com/frontend/scripts/qa/qa-palette-browser.mjs
tokens:
  - neutral
environments:
  observed:
    - dev
owner: Documentation owner
created: 2026-06-06
last_reviewed: 2026-10-18
review_status: needs audit
---

# Color

## Current Local Trial: Neutral

The owner requested a trial switch from Tailwind Slate to **Neutral** on 2026-10-18. The current local website uses Neutral for interface text, page surfaces, rules, controls, and map theming. Existing shade numbers and opacity values are retained. This visual trial is committed locally in runtime `4a339ef` and frontend `76ec360`; no production deployment or permanent palette decision is claimed. The documentation site's own theme is separate and remains unchanged.

Tailwind utilities name the actual palette (`text-neutral-600`, `bg-neutral-50`, etc.). Slate has not been remapped behind its old class names. Existing inline styling and native Craft field access remain. Frozen pre-migration icon comparison artwork retains its historical colors.

## Core Palette

The following values were read from compiled CSS tokens and converted to sRGB in local Chromium at 390 and 1440 px:

| Shade | Hex | Main role |
| --- | --- | --- |
| Neutral 50 | `#fafafa` | Content surfaces outside the post gradient |
| Neutral 100 | `#f5f5f5` | Post gradient endpoint, quiet hover fill |
| Neutral 200 | `#e5e5e5` | Page frame, topic circle, subtle separators/selected fills |
| Neutral 300 | `#d4d4d4` | Structural boundaries and circle hover |
| Neutral 400 | `#a1a1a1` | Owner-selected light topic label |
| Neutral 500 | `#737373` | Topic-label hover, medium details/controls |
| Neutral 600 | `#525252` | Secondary text, captions, dates |
| Neutral 700 | `#404040` | Prose, stronger hover/focus treatment |
| Neutral 900 | `#171717` | Primary control fill |
| Neutral 950 | `#0a0a0a` | Strongest text, outline icons, current navigation |

## Usage

| Use | Current treatment |
| --- | --- |
| Page shell | Neutral 200 frame and Neutral 50 content |
| Post boundaries | Full-post white-to-Neutral-100 vertical gradient with a 1 px Neutral 200 divider only between adjacent articles |
| Topic identity | Neutral 200 circle / 300 hover; Neutral 950 thin icon; Neutral 400 label / 500 hover |
| Post dates | Owner-edited normal body text in Neutral 600; image details retain their own metadata typography |
| Prose | `prose-neutral` on the shared Story Text renderer, plus existing explicit Neutral utilities |
| Navigation | Neutral 600 links with stronger Neutral 950 current/hover states and existing underline/dot treatments |
| Footer | [Shared footer](../components/navigation.md#footer) (December 13, 2026) uses the section or active homepage pane palette, with Graphite on standalone pages. Background and type change together in both themes. The photo wash uses the image’s lightness and hue with 65% of its chroma at 32% opacity. |
| Forms | Neutral borders, text, focus, and placeholder defaults; fixture selects use shared Neutral Lucide chevrons |
| Map | `readMapPalette()` reads `--color-neutral-*`; `themeMapStyle()` maps known provider color literals while preserving filters, geometry, expressions, alpha, and zoom behavior |

Semantic colors, photographs, signature/favicons, upstream map input literals, and third-party branding retain their existing identities. The map's output palette follows Neutral; its provider-color lookup keys remain the original strings needed for matching.

## Border And Divider Rules

Established at the owner's request, 2026-10-20, using the shared segmented control as the reference. Use this small set for new and touched interface work within the current Neutral palette:

| Role | Color | Tailwind utilities | Use |
| --- | --- | --- | --- |
| Standard border/divider | Neutral 300, `#d4d4d4` | `border-neutral-300`, `divide-neutral-300`, `bg-neutral-300` for drawn rules | Component outlines, table/box row dividers, segmented-control outlines and separators, structural rules. Use this by default. |
| Subtle border/divider | Neutral 200, `#e5e5e5` | `border-neutral-200`, `divide-neutral-200`, `bg-neutral-200` for drawn rules | Deliberately quieter framing or separation, such as page framing, the Nutrition outline, step ingredient boxes or low-emphasis repeated-content separators. Use only where the separation should recede. |
| Keyboard focus | Neutral 700, `#404040` | `focus-visible:outline-neutral-700` | Strong visible focus feedback, separate from the resting border. Retain the control's focus geometry. |

Within a component, use the same color for its outer border and internal dividers unless a documented component treatment, interaction or semantic state calls for a difference. Establish hierarchy through thickness and spacing before adding more shades. Owner-requested local refinement, 2026-10-21 above runtime `f47d90c`: the recipe Nutrition label uses a softer 6 px Neutral 200 outline while retaining its 2 px Neutral 300 summary-header rule and 1 px Neutral 300 internal dividers. This is a scoped exception that lets the thick frame recede without losing internal structure. Step ingredient tables use Neutral 200 for both their 4 px rounded outlines and 1 px row dividers. The earlier introduction facts box used Neutral 300 for its outline and row dividers. The owner-approved local metadata inset on 2026-10-21 supersedes that box with a Neutral 200/50 fill, no outer border or row rules, and Neutral 300 vertical dividers between authored metadata groups. The narrower layout has one split; the wide three-column layout separates servings, total time and compact prep/active facts. Its large serving count uses Neutral 500 at 86% opacity, a scoped owner-approved treatment to soften the numeral; large total-time numerals now share that color on desktop and phones. Compact Prep/Active values, labels and units remain Neutral 600. This supersedes the intervening Neutral 100 surface trial and adds no new color token. See [Recipe Content](../components/recipe-content.md#nutrition) and [Navigation](../components/navigation.md#reusable-segmented-control).

Use the existing Tailwind Neutral tokens explicitly in markup; do not hard-code the hex values or introduce duplicate color tokens. The stylesheet's existing base border fallback remains Neutral 200, so an unqualified `border` does not implement the standard component role. These rules do not change selected fills, text, icons, or semantic states. Existing header rules at Neutral 300/70 remain a scoped treatment; avoid creating further opacity variants without a component-specific reason. Unrelated existing components have not been migrated wholesale.

Evidence: local runtime `174f9f9` and frontend `0e18382`, 2026-10-20. The segmented control supplies the reference; Nutrition and introduction facts adopt it. This establishes a reusable border rule within the current palette, not a production release or a final decision on the entire Neutral palette.

Owner preference, 2026-10-21: open tables without side or top borders should not end with a bottom rule. Use dividers between rows and omit the final rule. The main recipe ingredient list adopts this locally; framed tables retain their enclosing border. Other open-table implementations have not been migrated wholesale.

The [table catalog](../components/tables.md) applies these roles intentionally: Editorial uses a Neutral 300 heading rule and Neutral 200 body separators; Measurement uses Neutral 200 between rows; Reference uses Neutral 200 for frame and rows; Nutrition retains its documented softer-outline/stronger-internal-rule treatment. The approved Overview implementation also omits its final rule.

## Map Palette

The [Places map](../patterns/places.md) reads its Neutral shades from compiled CSS through `readMapPalette()`. The browser converts those tokens to RGB for MapLibre, so map styling and interface styling use the same source. `themeMapStyle()` changes known color paint values while retaining provider layer filters, geometry, alpha, label rules, and zoom expressions. Unknown future provider colors remain available for deliberate review.

## Verification And Open Review

`qa:palette` samples page surfaces, header/footer, topic identity, post date, prose, forms, fixture, and generated map markers on the local site. Compiled Neutral tokens and sampled interface colors have equal RGB channels. It also checks the owner's current 10 px icon/label gap and 20/40 px date margins. The related layout suites cover responsive placement, form choices, and navigation separately.

The owner-selected **Neutral 400 topic label measures approximately 2.48:1 against Neutral 50**, below the 3:1 large-text criterion used in earlier reviews. Its lighter shade was retained for this trial; the identity browser report records the contrast result separately from rendering/layout success. This does not establish accessibility conformance. Final label contrast and palette acceptance remain design-review items.

## Earlier Slate Evidence

Earlier navigation and color work used Slate: the 2026-09-28 audit measured Slate 600 at approximately 7.25:1 on Slate 50 and 6.15:1 on Slate 200, with Slate 400 copyright on Slate 900 at approximately 6.78:1. These are historical measurements of different colors, not Neutral trial results. Later segmented-control reviews changed selection from a dark reversed fill to shade 200 with dark text. See [Navigation](../components/navigation.md) and [Places](../patterns/places.md) for their dated observations; their older Slate names identify the palette at those revisions.

Use this page for the current local palette and the dated component evidence for earlier releases. No production palette state was reverified for this trial.

Scoped gradient refinement, 2026-10-18: runtime changes committed locally at `f4b25ec` restore a white-to-Neutral-100 vertical gradient on posts and topic-layout samples. Each article restarts at white; stream borders remain between adjacent posts. About retains its separate Neutral 50-to-200 gradient. The earlier topic-label contrast measurement above was taken against the previous flat Neutral 50 background and is historical; final label contrast remains a review item.

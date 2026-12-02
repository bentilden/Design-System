---
title: Areas of Interest
type: pattern
status: observed
source_of_truth: observed production code
audience:
  - design
  - development
  - content
source:
  - bentilden.com/templates/_entry-content/default.twig
  - bentilden.com/templates/category.twig
  - bentilden.com/templates/_components/topic-identity.twig
  - bentilden.com/modules/identityicons/Catalog.php
  - bentilden.com/config/project/sections/areasOfInterest--d5c27177-1a21-4fd1-b1cb-2974d0e0fea4.yaml
  - bentilden.com/config/project/fields/areaOfInterest--fca4117f-c2a9-4d87-8c39-31d385b36c3e.yaml
classes:
  - bt-article-topic-*
accessibility:
  reviewed: false
  notes: Category icon links have labels in source; rendered icon semantics still need audit.
owner: Documentation owner
created: 2026-06-06
last_reviewed: 2026-06-06
review_status: needs audit
---

# Areas of Interest

## Work Release — 2026-12-01

Verified production runtime `d866bfe`, frontend source `19ff042`: Work opens with a logo-only rolling mosaic, three rows within its existing 335/495px height, square cells and 5px Neutral200 dividers. Its centered hover enlarges 1.025× with gentle entrance and tile handoff; pause and Previous/Next remain. There is no contents chooser, link beneath the mosaic or bottom Logos strip. Each tile opens the shared Logo viewer. The editorial catalogue retains existing published project stories, and category tabs appear only when eligible curated projects use that category; unknown/empty filters recover to All work. Newly authored portfolio stories are withheld. The independent Logos collection contains 26 marks with grouped variants and optional links to existing public projects in the viewer. Native schema/relations and media are independent from the project catalogue.

Sources: `_work/{index,mosaic,mosaic-showing,mosaic-controls,filters,catalogue}.twig`, `_logos/grid.twig`, `src/work-mosaic{,-showing}.js`. Live desktop/emulated-phone checks pass; physical-device/Safari coverage is not claimed. Earlier local/staging records below retain their historical scope.

Production follow-up, 2026-12-01, runtime `f8e80e8`: incomplete three-row logo mosaic columns append one or two repeated marks from the middle of the renderable collection. Authored logos retain their original order and all appear before the repeats. Empty or already complete collections receive none. The current 26-logo collection renders 27 cells; the standalone collection remains 26. Source: `_work/mosaic-showing.twig`; empty/small/complete/incomplete native rendering was checked locally. Production desktop/emulated-phone checks verify the complete final column and repeated mark’s loaded Logo viewer; all 39 release browser cases pass. Physical-device/Safari coverage is not claimed.

Production motion update, 2026-12-01, runtime `dbe5c26` with eased-button follow-up `af5ff65` (frontend `1bc3aca`): the three logo rows start staggered by zero, one-third and two-thirds of a tile pitch and move left at approximately 18/16/20px per second. Shared Pause/Play, hover/focus inspection, dragging and modal inspection hold the rows together. Each row loops with the same 5px seams; keyboard navigation can reveal the original mark after a row wraps. Source order, image files, grid height and enlargement remain unchanged. Without JavaScript the native complete grid remains horizontally scrollable.

Closing a pointer-opened viewer restores focus without creating a keyboard/hover hold, so a playing mosaic resumes; a stationary pointer must move before hover inspection re-engages. A real keyboard opener keeps its focus hold until focus leaves, and deliberate pauses/reduced-motion startup remain intact. Next/Previous use native smooth scrolling with browser easing, retaining paused state and current row offsets afterward; reduced motion uses an immediate step. Sources: `_work/{mosaic,mosaic-showing}.twig`, `src/work-mosaic.js`, `scripts/qa-work-mosaic-hover-browser.mjs`. Desktop and emulated-phone Chromium checks cover rates, loop seams/coverage, keyboard reachability, viewer return and manual easing. Physical-device/Safari and screen-reader coverage are not claimed.

Production navigation refinement, 2026-12-01, runtime `6e6f892` / frontend `f101cae`: Next/Previous travel 25% farther (approximately 594px at desktop widths or 390px on a 390px phone), retaining browser easing and immediate reduced-motion steps. The buttons preserve explicit playback state: automatic motion continues after the eased step when playing, while an intentionally paused mosaic remains paused. Native movement completes before automatic scroll writes resume; interrupted steps cannot leave playback held indefinitely. This supersedes the earlier rule that manual buttons select Pause. Row offsets, viewer return, drag/wheel pause, source content and media remain unchanged. Sources: `src/work-mosaic.js`, `scripts/qa-work-mosaic-hover-browser.mjs`. All 94 production motion cases and 39 shared release cases pass in desktop/emulated-phone Chromium; physical-device/Safari coverage is not claimed.

Production dynamics update, 2026-12-01, runtime `52e00a7` / frontend `cad402f`: hover/Pause/Play ease between rest and cruising speed over 400ms. Enlarged artwork stays aligned as the source decelerates. Mouse drag release adds bounded, decaying momentum without bounce; a new direct gesture takes control immediately, and a held drag creates no throw. Native touch momentum remains native. Reduced motion skips added easing/inertia; keyboard focus, modal inspection and hidden panels stop directly.

Dragging, touch swiping and horizontal-wheel navigation preserve selected playback. A playing mosaic continues after its glide/native scroll settles, including beneath a stationary pointer; a new deliberate pointer move restores hover inspection. Native scrolling finishes before automatic writes resume. Only the Pause control selects a persistent user pause, with an existing explicit pause and reduced-motion startup preserved. The larger eased Next/Previous controls keep their playback behavior. Sources: `src/work-mosaic{,-showing}.js`, `scripts/qa-work-mosaic-{hover,dynamics}-browser.mjs`. All 28 dynamics, 94 mosaic and 39 shared release cases pass in desktop/emulated-phone Chromium, covering easing, aligned previews, momentum/interruption and native-gesture handoff; physical-device/Safari and screen-reader coverage are not claimed.


Areas of Interest are the broad subject lanes for posts. They replaced the older "content type" language and are the current source of topic icons, listing routes, article topic classes, and broad navigation.

## Destination-Owned Identity

Local approved implementation, 2026-10-18, uncommitted above runtime `0221ddc`: the existing topic records, now native Structure entries, own the optional `identityIcon` field and visible topic title. The public defaults are:

| Topic title | Preserved slug | Initial Lucide icon |
| --- | --- | --- |
| Places | `photography` | `map` |
| Food | `cooking` | `cooking-pot` |
| Work | `design` | `pen-tool` |
| Blog | `blog` | `notebook-pen` |

The setup changes only the old Photography/Cooking/Design titles to their existing public labels. Topic IDs, routes, slugs, post relations, and `bt-article-topic-*` hooks remain intact. Places continues to open the [map](places.md).

## Template Contract

Posts obtain the native topic entry through `entry.areaOfInterest.one()` and read its `identityIcon`, title, and URL. The shared [topic identity](../components/article-content.md#article-icons) renders the selected icon above the post title. Slug-to-SVG includes and title-keyword icon guessing are removed from the ordinary renderer.

Verbb Icon Picker exposes the complete pinned [Lucide catalog](../components/icons.md#source-and-updates). The Homepage single owns its own `house` choice using the same field definition; Home belongs to a separate Single. Navigation links to these existing destination records and inherits their icon. Removing or relabeling a menu link does not remove a topic's identity.

Editor path: **Entries → Areas of Interest → topic → Identity → Identity icon**. Homepage: **Entries → Homepage → Identity → Identity icon**. Selecting or clearing an icon affects every place that reads that record. Styling remains contextual, not a field setting.

## Guidance

- Use Areas of Interest for broad subject identity only.
- Use entry type for content shape, such as story, gallery, featured image, or recipe.
- Use tags for specific cross-cutting subjects, places, tools, projects, or series.
- Keep identity icons single-color; retain the visible topic label and keyboard focus treatment. Navigation uses compact line icons; post headers use the circle treatment.
- Do not reintroduce `contentType` naming in new docs, templates, or Craft instructions unless documenting older migration history.

Entrification update, 2026-10-18: local uncommitted runtime changes above `9df63e7` replace the native Category element/group with Entry elements in the `areasOfInterest` Structure. Existing identifiers, slugs, URLs, fields, relations, and icon selections are retained. `areaOfInterest` is now an Entries field; `entry.areaOfInterest.one()` remains the template contract. The earlier category-based implementation evidence is historical. See [Craft Structure](../content-model/craft-structure.md#entrification).

Commit update, 2026-10-18: runtime `325a94f` contains the entrification implementation described above. The earlier uncommitted wording records the verification point. Staging deployment is separately authorized; production promotion is not.

Production naming update, 2026-12-01, runtime `7617e91`: the `workBackgroundColor` references above replace `workFieldColor`; its global name is Artwork background color and placement label is Background color. Existing field identity and authored color values are retained. Native staging/production configuration, Work/Photography/recipe routes and complete RSS were verified. Sources: placement Project Config and Work/Logo templates.

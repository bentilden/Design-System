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

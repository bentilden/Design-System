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
- Use entry type for content shape, such as story, gallery, featured image, recipe, or cheat sheet.
- Use tags for specific cross-cutting subjects, places, tools, projects, or series.
- Keep identity icons single-color; retain the visible topic label and keyboard focus treatment. Navigation uses compact line icons; post headers use the circle treatment.
- Do not reintroduce `contentType` naming in new docs, templates, or Craft instructions unless documenting older migration history.

Entrification update, 2026-10-18: local uncommitted runtime changes above `9df63e7` replace the native Category element/group with Entry elements in the `areasOfInterest` Structure. Existing identifiers, slugs, URLs, fields, relations, and icon selections are retained. `areaOfInterest` is now an Entries field; `entry.areaOfInterest.one()` remains the template contract. The earlier category-based implementation evidence is historical. See [Craft Structure](../content-model/craft-structure.md#entrification).

Commit update, 2026-10-18: runtime `325a94f` contains the entrification implementation described above. The earlier uncommitted wording records the verification point. Staging deployment is separately authorized; production promotion is not.

## Work Portfolio Presentation

Scoped local implementation, 2026-11-27, runtime `a5b148e` and frontend `44d5d14`: `/design` opens with a full-width artwork mosaic above its stationary introduction and curated project grid. This is local review behavior, not a production statement.

The Work area's native `workProjects` relation controls the complete index and next-project order. `workMosaic` independently selects multiple image placements per project, each linking to an eligible indexed project. `workIntroduction` supplies the stationary introductory paragraph. The Work tab is limited to the `design` topic. Existing post routes and the topic identity/header remain.

The mosaic has two interlocking rows, occasional full-height tiles and a single white 5 px gap at every seam, including the loop. Its artwork band is 495 px from 768 px and 335 px below that; controls and the global header are outside that height. Complete artwork is contained in per-placement solid fields; physical photographs may fill a field when the crop preserves the object. A deliberate detail needs a complete view elsewhere in the project.

One Alpine controller moves the composition at about 18 px/second through native horizontal scrolling. Visible Pause/Play, previous/next actions, hover/focus pauses, persistent pause after manual input and reduced-motion static startup are provided. Vertical wheel/touch scrolling remains native. Loop copies are `aria-hidden` with non-tabbable links; the original tiles and stationary project grid supply accessible navigation. Without JavaScript, original links and horizontal overflow remain available and controls stay hidden.

The native Posts `workProject` type uses `workBody`, an ordered Matrix of Text, Work artwork, Work comparison and Work motion. Existing Work posts may opt into this body while retaining legacy Gallery/Featured Image/Story content. With a body selected, that body supplies the detail presentation; otherwise the legacy presentation continues. Recipe and Cheat Sheet layouts are not extended.

Artwork blocks use `workImage`, `workFraming`, `workFieldColor`, `workArtworkScale`, `workCaption` and `workCredit`. Comparison blocks use ordered `workComparisonImages` and a caption for two to four complete views. These support varied print proportions and compact visual evolution without a page-wide renamed data model. Recognition is ordinary editable text, with explicit recipients, issue dates and contest years. Summary remains preview/SEO content. The same authored media appears in both Hide text modes; image inspection uses the shared viewer and full web derivative.

Native query caches are retained for unsaved child/image changes; eager loading is used only when there is no cached result. Responsive WebP sources include dimensions, placement-specific sizes, first-image priority and lazy loading. Private originals/evidence remain outside public content.

Sources: runtime `templates/_work/`, `modules/work/PresentationSchema.php`, `modules/work/Validation.php`, `templates/_components/responsive-image.twig` and `templates/_components/photo-viewer-item.twig`; frontend `src/work-mosaic.js`. Local checks use `scripts/work-qa.php`, `npm run qa:work-mosaic` and the runtime release QA script. Authenticated editor/Live Preview interaction and physical-device touch review are separate from the native/browser regressions.


Local addition, 2026-11-27 (runtime `fb8946b`, frontend QA `5eb5490`, identity-page follow-up): `workMotion` uses a native `workVideo` asset relation, optional `workImage` poster and `workCaption`/`workCredit`. It renders an HTML video with visible native controls, inline mobile playback, `preload="none"` and no autoplay. Playback remains available in Hide text mode while captions hide. RSS renders a poster/link to the project rather than relying on embedded video support. Two-image comparisons use two desktop columns and cap artwork height while keeping full proportions; larger comparisons retain four columns. Native regressions cover unsaved nested video relations after an earlier render, and browser checks decode/play the supplied 6.006-second clip. Sources: `templates/_work/motion.twig`, `templates/_work/feed.twig`, `templates/_work/comparison.twig` and `migrations/m261127_210000_work_motion.php`. This remains local-only.


### Local Logos Collection

Local implementation, 2026-11-29; not deployed. `/logos` presents a grid backed by an independent, ordered native Logos section. Each mark has an individual `/logos/{slug}` entry with complete artwork, a short description, optional credit and related Work/identity links. The existing collection Post and its legacy content remain preserved. Logos entries are separate from the Posts stream and curated Work cases.

The collection uses four desktop/two phone columns. A six-mark band near the Work introduction uses six desktop/three phone columns and links to the collection. Native `logoFeatured` selects that band; Structure order controls both presentations. `logoImage`, `logoNotes` and `logoCredit` supply individual entry content. `logoRelatedProjects` creates bidirectional identity/case navigation through an inverse query, and `logoRelatedLogos` supplies curated connections.

Real links work without JavaScript. Alpine adds the accepted centered 1.22× tile enlargement on mouse hover or keyboard focus, a 250 ms transition and a subtle shadow. Escape dismisses the preview; reduced motion removes transitions. There is no rotation, ripple, translation or independent inner-image zoom. Touch opens the entry on its first tap. Complete source artwork uses contain-fit rendering.

Source: runtime `a17473c` (`_logos/`, `_work/index.twig`, `_work/project.twig`, `_entry/default.twig` and `modules/work/LogoSchema.php`); frontend `902feac` (`src/logo-grid.js`). Local verification passed 51 native schema checks, six rolled-back draft/validation checks and 218 focused browser checks, plus the shared build/font/browser and release checks. Main collection, detail and Work-band layouts were inspected at phone and desktop sizes. This supersedes the earlier isolated-prototype-only presentation for the main collection; production remains unchanged.


Logo sizing refinement, local 2026-11-29 (runtime `8cad9e0`): Logos entries now expose the existing native `previewImage` field as **Grid presentation**. Shared logo grids prefer this optically balanced image and fall back to `logoImage`; the individual detail image remains the original `logoImage`. Separate complete presentations remove inconsistent exterior whitespace and tune visual weight without changing tile dimensions, padding or hover motion. The shared main/Work/related grid behavior passed 56 source/content preservation checks and 105 focused browser checks; phone/desktop views were inspected. No animation code, transition/transform markup or CSS classes changed. Not deployed.


Local brand-field follow-up, 2026-11-29 (runtime `fedb0ff`): the Logo editor reuses native `workFieldColor` as **Presentation background**. Blank falls back to white; the shared grid’s tile and raised panel plus the individual detail figure use the same field. SchoolScout uses its supplied yellow (#ffcc00) across the complete surface. Image backgrounds match it, preventing an isolated colored strip. Primary/grid images can be replaced independently through `logoImage`/`previewImage`; native IDs, ordering and relationships remain. The same centered 1.22×/250 ms hover and reduced-motion behavior remain; no animation JavaScript changed. Verification passed 22 preservation checks and 23 focused phone/desktop browser checks, plus the frontend build. Not deployed.

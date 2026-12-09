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

## Local Section Browsing Modes

Scoped local implementation, 2026-11-30, uncommitted `category.twig` and `_components/{section-view-navigation,section-posts}.twig`: Work defaults to Portfolio and Food to Explore. Both offer Posts last in the shared segmented control. Their existing browse renderers remain; Posts uses native published `posts`, `hideFromStream(false)` and the category relation, newest first with an ID tie-breaker, 15 entries per page. Work projects use their existing concise stream renderer; other entry types keep their native listing treatment. The curated Work collection remains separate from the chronological stream. Direct `?view=posts`, pagination and no-JavaScript links work; page-two paths default to Posts and switching to browse returns to page one. No content, schema or original media changes; not deployed. See [shared navigation](../components/navigation.md#reusable-segmented-control).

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

Temporary launch presentation, verified on staging 2026-12-01: the main Work mosaic shows only Logos. The mosaic has three logo rows within its existing 335/495px band. The toolbar retains pause and Previous/Next without a center link; there is no content chooser or hidden Projects panel, and old `?mosaic=projects` links cannot restore one. The existing 1.025× hover, neutral separators, Logo viewer, pause and Previous/Next controls remain. Rendering does not require project mosaic placements or curated project entries. Project catalogue rendering stays independent, allowing an interface/logo release to retain existing published stories while later cases continue in authoring. Source: runtime `_work/{index,mosaic,mosaic-showing,mosaic-controls,filters}.twig`, frontend `src/work-mosaic-showing.js`. This supersedes the chooser description below for the actual `/design` route; retained dev studies still demonstrate both collections. Verified on staging; not deployed to production. The bottom Logos footer/collection strip is removed.


Earlier actual dev implementation, 2026-11-30, then-uncommitted runtime `_work/{index,mosaic-showing,mosaic-controls,catalogue,filters,project-preview}.twig` and frontend `work-portfolio.js` / `work-mosaic-showing.js`: `/design` now uses the reviewed rolling mosaic above an editorial catalogue. The opening is the mosaic, followed by a modest Project stories heading, category controls/counts, two supporting projects and a compact three-column desktop remainder. Filtering preserves native order and recomposes that hierarchy. Titles precede complete preview images, and both link to the native project story. The previous competing topic identity/introduction and small featured-logo band are not rendered; their CMS content is retained. At that checkpoint a footer link led to the full Logos collection; the December 1 staging refinement removes it. Historical presentation below describes the earlier implementation.

Before the logo-only launch refinement, the carousel's native Showing: Projects/Logos chooser changes only its rolling contents; Portfolio/Posts is the page mode. Projects retains the curated `workMosaic` placements and white 5px seams. Logos follows native Structure order, uses balanced `previewImage` and complete `logoImage`, and keeps square-cornered rectangular fields with Neutral 200 5px interior and top/bottom separators. Logos open the grey Logo viewer with eligible project links. Complete native Asset URLs replace study-only media copies. Original artwork, relations, metadata and current eligibility remain. Native `logoFeatured` metadata and the older featured-band component remain available but do not select the rolling Logos panel.

All source uses native fields and cached unsaved relations. Local checks pass native Work/taxonomy preservation, responsive catalogue/filter/history, native media delivery, viewer, keyboard/no-JavaScript and carousel interactions. Actual routes contain no dev-template imports or comparison UI. This is local dev implementation, not production deployment. See [responsive section navigation](../components/navigation.md#reusable-segmented-control).

Scoped local implementation, 2026-11-27, runtime `a5b148e` and frontend `44d5d14`: `/design` opens with a full-width artwork mosaic above its stationary introduction and curated project grid. This is local review behavior, not a production statement.

The Work area's native `workProjects` relation controls the complete index and next-project order. `workMosaic` independently selects multiple image placements per project, each linking to an eligible indexed project. `workIntroduction` supplies the stationary introductory paragraph. The Work tab is limited to the `design` topic. Existing post routes and the topic identity/header remain.

The mosaic has two interlocking rows, occasional full-height tiles and a single white 5 px gap at every seam, including the loop. Its artwork band is 495 px from 768 px and 335 px below that; controls and the global header are outside that height. Complete artwork is contained in per-placement solid fields; physical photographs may fill a field when the crop preserves the object. A deliberate detail needs a complete view elsewhere in the project.

One Alpine controller moves the composition at about 18 px/second through native horizontal scrolling. Visible Pause/Play, previous/next actions, hover/focus pauses, persistent pause after manual input and reduced-motion static startup are provided. Vertical wheel/touch scrolling remains native. Loop copies are `aria-hidden` with non-tabbable links; the original tiles and stationary project grid supply accessible navigation. Without JavaScript, original links and horizontal overflow remain available and controls stay hidden.

The native Posts `workProject` type uses `workBody`, an ordered Matrix of Text, Work artwork, Work comparison and Work motion. After the 2026-12-01 authoring cleanup (`8d893f8`), project detail and feeds use this body exclusively. Story, Gallery and Featured Image no longer expose Work presentation or organization controls. Their ordinary content continues through their native renderers, including Stories classified under Work. Native selectors require Work project type; public project eligibility also requires the Work topic. Recipe and Cheat Sheet keep their structured layouts.

Artwork blocks use `workImage`, `workFraming`, `workBackgroundColor`, `workArtworkScale`, `workCaption` and `workCredit`. Comparison blocks use ordered `workComparisonImages` and a caption for two to four complete views. These support varied print proportions and compact visual evolution without a page-wide renamed data model. Recognition is ordinary editable text, with explicit recipients, issue dates and contest years. Summary remains preview/SEO content. The same authored media appears in both Hide text modes; image inspection uses the shared viewer and full web derivative.

Caption-control release, 2026-12-07, production runtime `fb8970d` / `20261207134550`, frontend QA `d7794ce` (local implementation `d51d96a`): comparison images now use native `workComparisonItems` entries, each with `workImage` and the same Captioned Image Asset / Custom / None caption and credit/details selectors. Optional overrides appear only for Custom; explicit empty values suppress fallback. The parent `workCaption` is labeled **Comparison caption** and remains separate. Page, viewer and feed share resolved per-image metadata and never use an asset filename as visible caption text. Caption styling uses the existing shared formatter. Hide text hides inline metadata while retaining images. Equal-height ratio-weighted geometry is preserved, with weights normalized to fill portrait-only rows. Sources: `_work/comparison.twig`, `_work/comparison-image.twig`, `_work/feed-component.twig` and `ComparisonSchema.php`; 229 native and 149 responsive browser checks pass, including 390/768/1440 px with and without JavaScript. Production activation and native readiness are verified by a matching HTTPS artifact receipt and passing CI smoke checks; no portfolio content/media was published. Earlier title-label descriptions below are historical.

Local comparison layout checkpoint, 2026-12-06, runtime `ed1041e`: Work comparison images use aspect-ratio-weighted columns so complete images share equal height and collectively fill each row, excluding the existing gutters. Two to four images form one desktop row; below 768 px they form independently proportioned pairs, with a full-width odd final view. The per-image viewport-height cap is removed. Titles, captions, original order and shared viewer links remain. Geometry/no-JavaScript/viewer checks and local release QA pass. Production rollout, 2026-12-06: the two-file layout fix is deployed as runtime `a1e03fd` in release `20261207055725`; the surrounding text describes its tested implementation. No comparison content or media was published. Sources: `_work/comparison.twig`, shared responsive-image/viewer components.

Native query caches are retained for unsaved child/image changes; eager loading is used only when there is no cached result. Responsive WebP sources include dimensions, placement-specific sizes, first-image priority and lazy loading. Private originals/evidence remain outside public content.

Sources: runtime `templates/_work/`, `modules/work/PresentationSchema.php`, `modules/work/Validation.php`, `templates/_components/responsive-image.twig` and `templates/_components/photo-viewer-item.twig`; frontend `src/work-mosaic.js`. Local checks use `scripts/qa/work-qa.php`, `npm run qa:work-mosaic` and the runtime release QA script. Authenticated editor/Live Preview interaction and physical-device touch review are separate from the native/browser regressions.


Local addition, 2026-11-27 (runtime `fb8946b`, frontend QA `5eb5490`, identity-page follow-up): `workMotion` uses a native `workVideo` asset relation, optional `workImage` poster and `workCaption`/`workCredit`. It renders an HTML video with visible native controls, inline mobile playback, `preload="none"` and no autoplay. Playback remains available in Hide text mode while captions hide. RSS renders a poster/link to the project rather than relying on embedded video support. Two-image comparisons use two desktop columns and cap artwork height while keeping full proportions; larger comparisons retain four columns. Native regressions cover unsaved nested video relations after an earlier render, and browser checks decode/play the supplied 6.006-second clip. Sources: `templates/_work/motion.twig`, `templates/_work/feed.twig`, `templates/_work/comparison.twig` and `migrations/m261127_210000_work_motion.php`. This remains local-only.


### Local Logos Collection

Authoring cleanup, 2026-12-01 (`8d893f8`): the legacy `/logos` Post is ordinary Gallery content and is outside project eligibility/selection because it is not Work project type. Its content and status are preserved. The independent Logos Structure, balanced images, variants and project relations continue serving the Work mosaic and project pages. The collection/grid experiment below is historical; no slug-specific collection dispatch remains.

Local revision, 2026-11-29; not deployed. `/logos` presents a grid backed by an independent, ordered native Logos Structure. Logo records have no individual public URLs. Every mark opens the shared viewer in Logo mode. An eligible `logoRelatedProjects` relation supplies a “View project” link inside the viewer; a mark without a story has no project link. Substantial process, applications and narrative belong in a Work project. Reuse an existing case when it already tells that story; a few artwork variants alone do not require a new project.

The collection uses four desktop/two phone columns. Main and featured logo grids use a fixed 5 px gap at all breakpoints, matching the Work mosaic. A featured band near the Work introduction uses six desktop/three phone columns and links to the collection. Native `logoFeatured` selects that band; Structure order controls both presentations. The existing collection Post and legacy content remain preserved. Logo records stay separate from Posts and curated Work cases.

`logoImage` stores complete artwork. Optional `previewImage`, labeled **Grid presentation**, provides a statically balanced rendition without cropping the mark. `workBackgroundColor`, labeled **Background color**, defaults to white and colors the complete tile and raised panel; SchoolScout uses yellow. Keep sizing adjustments static rather than changing the shared animation. Optional `logoReducedSpacing` (**Reduced grid spacing**, default false) reduces tile insets for unusually wide marks that already fill their prepared canvas; it preserves complete artwork and the shared transform/transition. `logoNotes`, `logoCredit` and `logoUnlaunched` retain editorial context without appearing in the collection.

Native full-artwork links work without JavaScript; Alpine opens every mark in the shared viewer, with an optional project link inside it. Marks without projects remain inspectable. Alpine adds the accepted centered 1.22× tile enlargement on mouse hover or keyboard focus, a 250 ms transition and a subtle shadow. Escape dismisses the preview; reduced motion removes transitions. There is no rotation, ripple, translation or independent inner-image zoom. Touch opens the artwork viewer on its first tap. Complete artwork uses contain-fit rendering. Hover does not display a separate name below the grid.

Ordered `logoVariants` images appear together on associated project pages with native asset titles as captions. Variants for unlinked marks remain available in the editor. An inverse `logoRelatedProjects` query supplies these groups; curated `logoRelatedLogos` relations connect related Work projects, excluding unavailable projects, duplicates and the current case. A logo record never becomes an intermediate navigation page.

Sources: local runtime `88f761f` / `0e3ea21`, frontend QA `b970827` / `08d9c04`; runtime `modules/work/LogoSchema.php`, `scripts/qa/logos-qa.php`, `templates/_logos/`, `_work/index.twig` and `_work/project.twig`; frontend `src/logo-grid.js` and `scripts/qa-logos-browser.mjs`. The current local revision supersedes the standalone-logo-page implementation in runtime `a17473c`. Artwork preparation continues the sizing/background work in `8cad9e0` and `fedb0ff`; animation source remains unchanged from frontend `902feac`.

Local verification: 75 native schema checks, 192 content-preservation checks and 201 focused browser checks passed; the final hover-label removal passed 14 additional phone/desktop checks. Browser coverage includes phone/tablet/desktop grids, the then-current direct project navigation and unlinked marks, grouped project variants, no-JavaScript navigation, keyboard behavior, reduced motion and removed detail routes. Frontend build/font and local release checks passed. Authenticated editor interaction and physical-device testing are not claimed. Production remains unchanged.


Further local verification, 2026-11-29: native per-mark spacing and updated artwork passed 163 content-preservation checks, 78 schema checks, 210 core browser checks and 20 focused geometry/placement checks. The spacing override increased the selected wide mark by 16% on desktop and 19.2% on phone while retaining contain-fit rendering and the shared hover. Full/isolated builds, font and local release checks passed. Sources: `logoReducedSpacing` in `modules/work/LogoSchema.php`, native Logo configuration and `_logos/grid.twig`, plus `scripts/qa-logos-browser.mjs`. This is local work and does not establish production behavior.

Source checkpoint for the spacing follow-up: runtime `68a322b`, frontend QA `65a9bc6`; local, not deployed.


Local spacing refinement, 2026-11-29: `_logos/grid.twig` reuses the existing `gap-[5px]` utility. Browser inspection at 390/768/1440 confirmed matching main/featured/Work-mosaic gaps and no overflow; desktop hover remains centered 1.22×. Media, compiled CSS and viewer/hover source are unchanged. Image-delivery/fit verification was limited by development CDN DNS resolution in the automated browser. Viewer behavior is unchanged.

Spacing source checkpoint: runtime `6aa29c7`; local, not deployed.

The subsequent local [Logo/Layout viewer trial](../components/galleries.md#local-logo-and-layout-viewer-modes) adds inspection modes inside projects; logo-grid click destinations remain unchanged.


Viewer follow-up, local 2026-11-29: grid destinations now open artwork first, with optional per-item story links, as documented in [gallery modes](../components/galleries.md#local-logo-and-layout-viewer-modes). Grid preview relations were refreshed to remove surplus canvas; complete viewer artwork and hover motion remain. This supersedes the earlier navigation verification above.


## Local Work Categories And Browsing

Scoped implementation, 2026-11-30; not deployed. Work remains one destination and one native ordered `workProjects` relation. Each project is one existing Post/canonical URL, with a flexible sequence of authored `workBody` text, artwork, comparisons and motion. Multiple applications or category assignments do not create more project records. This supersedes the earlier published-only selector rule: upcoming canonical projects may be curated before publication; unavailable projects are omitted publicly while retaining their order.

| Stable key | Public label | Definition |
| --- | --- | --- |
| `identity` | Identity | Organizational and event identities, visual systems, substantial extensions or stewardship of existing identities. |
| `editorial` | Editorial | Magazines, books, newspapers, guidebooks, reports and other publication design. |
| `events` | Events | A body of work around one event, including identity, promotion, programs, signage, wayfinding and applications. |
| `campaigns` | Campaigns | Coordinated communication for a particular audience, message and intended action. |
| `web-applications` | Web & Applications | Websites, interfaces and software applications, reflecting the creator’s design, interaction, functionality and development contribution. |

Definitions are URL-less, ordered, versioned native `workCategories` entries with stable UIDs/keys and editable labels/descriptions. `workCategories` on projects is a multiple-entry relation. Visitor tabs show only categories used by eligible projects in the complete curated catalogue, plus **All work** when projects exist. The available tabs stay stable while filtering; unpublished-only categories are omitted, and an unavailable category URL falls back to All work. Empty catalogues show no category tabs. The five backend definitions remain available for authoring. Native `workDescriptors` entries provide an extensible discipline/format vocabulary; selected terms render quietly on project pages rather than as a competing navigation. Use concrete formats and precise physical/design contributions. Category assignment does not imply authorship of a larger campaign or application.

Historical sequence before the 2026-11-30 dev implementation above: full-width mosaic, short introduction, category controls, unified stationary index, then the smaller Logos selection. Native query links (`?category=editorial`, etc.) work on the server without JavaScript. Alpine enhances them with immediate filtering, active `aria-current`, live counts and Back/Forward support. Enter/normal links and arrow/Home/End keys work; the current catalogue controls scroll horizontally on phones. Canonical identities deduplicate results without changing editorial order. Unknown categories fall back to All work; empty categories retain controls and a useful recovery link.

`workFeatured` permits a project’s curated mosaic tiles without controlling index membership, category assignment or order. Multiple native `workMosaic` placements may feature one project, represented once in the stationary index. The featured mosaic stays independent of the current category filter. `workImageFit` adds explicit complete-image/intentional-crop choices, and `workImagePosition` supplies nine positions. These remain independent of tile geometry, background, artwork scale and the unchanged motion controls. Full designs, screenshots and physical objects retain proportions; choose crops deliberately.

`workDates` describes historical work independently of native publication status/`postDate`; omit unknown dates. Use specific roles and separate photo/design credits. Existing flexible templates support editorial sequences, event applications and meaningful interface workflows, without mandatory narrative headings. Preserve authentic period styles and distinguish original screenshots, restored captures and reconstructions in captions.

Sources: local runtime `2f93125` and frontend `9f888f7`; `modules/work/{TaxonomySchema,Validation,WorkVariable}.php`, the taxonomy content migration, `templates/_work/{index,card,mosaic,project}.twig`, and frontend `src/work-filter.js`. Native schema/render tests and Chromium checks cover multiple membership, unique order, upcoming visibility, independent features, desktop/mobile/keyboard/history/no-JavaScript filtering and the retained mosaic contract. Local media copies/marked geometry fixtures were used for browser delivery; CDN delivery, physical devices and authenticated editor interaction are not established. See [gallery modes](../components/galleries.md#local-logo-and-layout-viewer-modes) for artwork inspection. No production publication.


Local section-view enhancement, 2026-11-30: actual Work Portfolio/Posts and Food Explore/Posts now switch in place through native HTML fetched on first use, retaining live view state for return visits. Direct server rendering, no-JavaScript links and native pagination remain available. See [navigation](../components/navigation.md) for behavior, source and verification limits. Places retains its existing view controller. No content-model changes or production release.


### Scrolling Work Mosaic Hover

Local refinement, 2026-12-01: the scrolling mosaic previews mouse-hovered or keyboard-focused project/logo tiles at **1.025×**, centered on their unchanged source rectangle. Use a 350 ms ease-in-out transition (`cubic-bezier(0.4,0,0.2,1)`) and subtle shadow; the stationary logo grid keeps its 1.22× scale. No rotation, ripple, translation or inner-image zoom. Reduced motion removes the transition; touch activates normally and retains native swiping.

The raised layer escapes vertical scrollport clipping while the page edges contain horizontal overflow. Neighboring cells, seams and band height stay fixed. Preview pauses automatic movement and retains each tile's native project/viewer destination. The visual copy is excluded from keyboard/gallery collections. Exit/Escape, drag, scroll, resize, collection switches and section hiding clear it. Sources: runtime `templates/_work/mosaic.twig`; frontend `src/work-mosaic.js`, `src/work-mosaic-showing.js`, `scripts/qa-work-mosaic-hover-browser.mjs`. Local Chromium verifies 49 focused cases with native media and emulated touch; physical devices and other engines remain unverified. Media/assets are unchanged; not deployed.


Top-row stacking correction, local 2026-12-01: the [section-control layer](../components/navigation.md#section-controls-and-raised-artwork-layers) sits above the expanded mosaic, which sits above the global header and page content. The header no longer shares a stacking context with the segmented control. This corrects header occlusion that the earlier bottom-edge geometry checks missed; scale and timing remain unchanged.


Further owner refinement, local 2026-12-01: scrolling mosaic expansion is now 1.025×, with a slower 350 ms ease-in-out entry/exit. An external 5 px outline matches its collection's existing dividers: white for Projects, Neutral 200 for Logos. The outline does not reduce the artwork area or change cell geometry. The complete tile scales as before; no inner-image zoom. Dismissal cleanup follows the 350 ms transition. Existing stacking, reduced motion and interactions remain. All 67 focused native-media Chromium checks pass, including border color/width, top-row layering, stationary neighbors, native actions, keyboard, loop copies and emulated touch. Sources: the same mosaic templates/controller and hover QA above. Assets/content remain unchanged; not deployed.


Tile-to-tile refinement: the initial hover lifts over 350 ms; adjacent targets retain the 1.025× raised scale and crossfade over 200 ms instead of restarting growth or moving a frame across the grid. Outgoing artwork briefly fades/settles independently and is inert, excluded from galleries/keyboards and removed after the fade. Rapid panning retains this handoff; immediate dismissal, scroll, resize and collection/section changes clear any departing copies. Reduced motion switches immediately.


Scoped local naming update, 2026-12-01, uncommitted above runtime `13f3a40`: the `workBackgroundColor` references above replace `workFieldColor`; its global name is Artwork background color and placement label is Background color. The same field identity and authored color values are retained. Sources: field/placement Project Config and Work/Logo templates; no production application is claimed.

Production naming update, 2026-12-01, runtime `7617e91`: the `workBackgroundColor` references above replace `workFieldColor`; its global name is Artwork background color and placement label is Background color. Existing field identity and authored color values are retained. Native staging/production configuration, Work/Photography/recipe routes and complete RSS were verified. Sources: placement Project Config and Work/Logo templates. This production confirmation supersedes the December 1 local-only field-naming observations above.

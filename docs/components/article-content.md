---
title: Article Content
type: component
status: observed
source_of_truth: observed production code
audience:
  - design
  - development
  - content
source:
  - bentilden.com/templates/_entry-content/default.twig
  - bentilden.com/templates/_components/entry-header.twig
  - bentilden.com/templates/_components/posted-date.twig
  - bentilden.com/scripts/post-header-layout-qa.php
  - bentilden.com/templates/dev-test/topic-layouts.twig
  - bentilden.com-css/scripts/qa-topic-layouts-browser.mjs
  - bentilden.com/templates/_components/entry-preview-image.twig
  - bentilden.com/templates/_matrix/text.twig
  - bentilden.com/templates/_components/content.twig
  - bentilden.com-css/src/work-content-flow.js
  - bentilden.com/templates/_components/text-content.twig
  - bentilden.com/templates/_partials/entry/captionedImage.twig
  - bentilden.com/modules/content/Images.php
  - bentilden.com/modules/content/EditorialSchema.php
  - bentilden.com/modules/content/Editorial.php
  - bentilden.com/templates/_components/callout.twig
  - bentilden.com/templates/_components/resource.twig
  - bentilden.com/templates/_components/content-map.twig
  - bentilden.com-css/src/content-map.js
  - bentilden.com/templates/svg/photography.twig
  - bentilden.com/templates/svg/cooking.twig
  - bentilden.com/templates/_matrix/featuredImageMedia.twig
  - bentilden.com-css/src/components/site.css
classes:
  - bt-article
  - bt-title
  - bt-text
accessibility:
  reviewed: false
  notes: Heading hierarchy, icon semantics, mobile hidden content, and rendered image alt behavior need audit.
owner: Documentation owner
created: 2026-06-06
last_reviewed: 2026-06-06
review_status: needs audit
---

# Article Content

Blockquote punctuation, verified 2026-12-02: runtime `ea15b97` suppresses automatically generated opening and closing quotation marks throughout the site’s prose wrappers. Blockquotes retain their border, spacing and authored punctuation. Phone/desktop checks with and without JavaScript confirm the quote text and layout match the pre-release baseline; only CSS-generated marks disappear. This applies to Content/Commentary/Work Content, legacy Text and applicable recipe/reference prose. No content rewrite is required.

Production confirmation, 2026-12-01: runtime `f4f3683` and frontend `88dda62` deploy the CKEditor Content/Commentary foundation and editor-control follow-up to staging and production. The toolbar groups writing, lists/structure, Image/Video/content insertion, formatting, and code/search/source/fullscreen; fullscreen is last. Drop cap paragraph follows Paragraph, Image has one insertion route, and Video supports uploads or YouTube/Vimeo in full Content contexts. Call to Action and clearer media handles retain native identities. Cheat Sheet Background uses Content (including existing photos); Preview Image remains separate metadata. Both environments passed native migration/source checks and phone/desktop/no-JavaScript browser checks with their own content preserved. This supersedes earlier development-only qualifications for these changes; dated observations keep their original scope. Source: native Project Config, `modules/content/CompositionRelease.php`, shared content/Video templates and frontend Work content flow.

Content-column correction, verified in production 2026-12-02: runtime `92da911` / release `20261202160134` replaces per-child font-relative widths with one root-font-relative prose measure (65rch, with a rem fallback), and limits wide layout to explicit media components. Headings, lists, quotes, code, table figures, HTML and Call to Action align. All four image presets and grid/inline Gallery widths are retained. Candidate CSS passes 32 phone/desktop/JavaScript/no-JavaScript/fallback checks; eight live alignment checks pass. All four image widths and both gallery modes retain their previous sizes, and authored data is unchanged. This supersedes the diagnosed behavior recorded below.

Scoped production investigation, 2026-12-02: the widened Content wrapper has a known alignment regression on `/an-ai-generated-cocktail` and `/recipe-search-engine`. Each child resolves its own `65ch` maximum against its font metrics, making headings wider than paragraphs; a blanket component exception also expands HTML to the page container. At 1440 px the measured prose/H3/HTML widths are 654/848/1216 px. Mobile clamping hides the discrepancy. Content order is intact. A shared prose-column measure and type-specific media breakout policy were needed; the correction above addresses them. Source: runtime `_components/content.twig:1`, `_components/text-content.twig:55–56`, introduced in `f75c87a1`; live Chromium at 390/1440 px and temporary browser-only width overrides confirmed the cause. Earlier size/containment checks did not verify heading/embed alignment.

## Development CKEditor Bodies

Scoped development implementation, 2026-12-01, runtime `210528a` and frontend `278a1e0`: narrative paragraphs/headings/lists/tables are authored directly in CKEditor Content, with native embedded entries in reading order. Story, Work, Recipe Overview and Cheat Sheet Background support Gallery embeds and [Captioned image sizes](captioned-image.md#development-content-profiles). Both standard and Work editors display **Content**. Gallery/Featured Image use **Commentary**, keeping their defining primary-media layouts and current illustration width. Structured recipe/reference fields and About retain their existing roles.

The document renderer preserves complete authored HTML wrappers across entry chunks. Prose keeps its reading measure while enhanced media can use the page container. Work uses Alpine to hide complete prose branches while leaving embedded media visible, including media within lists and quotations; ordinary reading remains available without JavaScript. Feed output follows document order; Recipe/Cheat Sheet print keeps its existing text-focused presentation and omits media components. Styling uses inline Tailwind utilities. This is verified development behavior, not a staging/production release claim.

Development editor follow-up, 2026-12-01, runtime `9f892a8` / frontend `a50a198`: **Call to Action** replaces Button (`callToAction`); Gallery uses `imageGallery`, the retained primary-image wrapper uses `featuredImageMedia`. Entry identities and content are retained. Work artwork uses a palette icon; comparison uses columns; Video uses film. Owner-assigned Call to Action/Gallery/HTML icons are preserved.

**Video** generalizes Work motion as the same native entry type. A dedicated toolbar button in Story, Work, Recipe Overview and Cheat Sheet Background opens its native editor: choose an upload or YouTube/Vimeo URL, with optional caption/credit and an upload poster. New uploads use Content Images; existing files remain valid. Responsive provider players are lazy and titled, never autoplay, and have a direct provider link. Native uploads retain visible controls. Work Hide text leaves the video visible while hiding captions; feeds keep page/provider Watch links and text; print omits media. Commentary retains its narrower supporting-image policy. The stock media URL toolbar is removed; the single Video component handles both sources.

**Drop cap paragraph** follows Paragraph in the block dropdown; the old sole Styles option is removed. Only paragraphs receive `bt-dropcap`, including paragraphs within lists/quotes. Choosing Paragraph or a heading removes the preset. Existing paragraph markup survives native save/reopen; inline utilities target `p.bt-dropcap`. Source: `modules/content/{Composition,EditorSchema,Video}.php`, `_components/video.twig`, matching native config; local native save/reopen and 390/1440 Chromium checks passed. Provider frames were stubbed during browser QA; actual provider playback and other browsers are not claimed.

Local update, 2026-10-18: the approved topic header replaces the previously retained filled category artwork with the CMS-selected [Lucide identity](icons.md). This implementation is uncommitted above runtime `0221ddc` and frontend `f2ff4d5`; it has not been deployed.

Article content is the central pattern for the site. It brings together Area of Interest icons, display titles, metadata, prose, media, and galleries.

## Editorial Components On Development

Implemented and checked on dev, 2026-12-02 (runtime `3a590df`, frontend `e4c5542`): Callout, Resource and Map are native CKEditor embeds in Content, Work Content and Commentary. This is development behavior; staging and production have not received these components. Entry-type names/icons and all existing image/Gallery restrictions remain native editor configuration. Short recipe/reference fields retain their separate roles.

| Component | Authoring | Reader treatment |
| --- | --- | --- |
| Callout | Note/Tip, optional `componentHeading`, bounded `calloutText` supporting emphasis, links and lists. No media or recursive embeds. | Border-free Neutral 200 inset, 20/24px padding, 12px label, 18px heading and 16/26px body. |
| Resource | Native `resourceLink` to a Post, website or Asset, with optional Label title override; `resourceSummarySource` selects Source/Custom/None and reveals `resourceSummary` only for Custom. | Editorial reference in the prose column: quiet Neutral 300 rules, a small contextual label, Standard 20/27.5px title and 16/26px summary with 4px gap. No decorative icon or separate action button. |
| Map | Optional `componentHeading`/`mapIntroduction`; `mapPlaces` holds ordered Map place entries, each relating `mapLocation` to local `mapPlaceNote`. Shared Locations own `locationPosition` and optional `locationWebsite`. | Square-edged Neutral 800 map/header with a padded Neutral 900 legend, restrained grayscale cartography, lettered pins and one index. Clickable legend rows use a pointer cursor; explanatory text keeps its normal cursor. Notes open beneath the selected name. The map and index sit beside one another when the component has enough room, stacking otherwise. Provider attribution is left-aligned. |

Map and Resource use container queries so side-column Commentary stacks correctly on wide screens. Maps can use the wider Content measure while staying within Commentary's existing column. Native Gallery/Featured Image media composition is unchanged. Recipe Overview's prose overrides exclude these editorial embeds so their type roles/spacing remain consistent.

Map loads the existing MapLibre/OpenFreeMap integration near the viewport. Selection retains the area overview. Nearby targets separate with small geographic leaders when necessary. Keyboard controls retain focus, and a readable native place list/links remain available without JavaScript or if the map provider fails. Names, coordinates and website belong to the shared Location; notes belong to this map. Place references do not rewrite photograph GPS or create photo-viewer records.

Development photo-layer addition, 2026-12-02, with controls refined 2026-12-03: each Map has native `mapPhotos` (Area photos): Show by default, Show on demand, Do not show. None is the default and fallback. Enabled embeds offer a labelled Photos toggle button; photos add to the lettered locations and never replace the place index or selected notes. The layer follows the viewport, reuses the main Places square thumbnails/collision stacks and shared viewer, and supplies loading/empty/retry states plus a View photos action that opens the current viewport collection directly in the shared lightbox. Curated pins stay outside photo grouping and retain hit-target priority; toggling does not refit. Plus/minus controls and a Reset map icon provide zoom/restoration with 44px targets, keyboard support and disabled zoom-limit states; there is no Return to places link. Per-embed state and stack IDs are independent. Public Photos-volume uses across topics and Work photo placements are eligible; publication/visibility checks remain authoritative. Representative Location positions are associations, not exact capture claims. This remains dev-only, with no existing-entry resaves or production deployment. Source: runtime `modules/places/{Payload,AreaPhotos}.php`, `modules/places/controllers/PhotosController.php`, `_components/content-map.twig`; frontend `src/{content-map,content-map-photos,photo-map-marker,places-stacks}.js`. Initial photo-layer version verified at runtime `6864cb0` / frontend `b5b1ba0`: 129 native editor checks, 20 transactional query checks, 112 photo-layer browser assertions, 78 existing Places stack checks, 23 existing editorial layout/fallback scenarios and 68 geometry/data/hierarchy/stack unit checks pass. Real-provider screenshots were inspected; full frontend/font/runtime/RSS and existing-route smoke checks pass. Chromium coverage does not establish a full cross-browser or assistive-technology audit.

Embedded Map control refinement, 2026-12-03: owner-requested zoom buttons and direct View photos action supersede the initial reset-link/photo-disclosure presentation. View photos does not list images inline. Closing the lightbox restores focus to its opener; moving the map disables the action until current-area photos are refreshed. A compact Reset map icon beside the zoom buttons restores initial authored framing while preserving photo visibility and the selected note. Photos toggle, zoom and reset form one joined toolbar above the map, with consistent borders/44px height. Photos uses an image icon, visible text and aria-pressed fill rather than a miniature sliding switch; the label stays visible in narrow columns. Controls remain local to their embed and selected place notes persist. Open map is a secondary Neutral 400 link with a thin muted underline and trailing decorative external-link icon. Provider attribution stays left-aligned at 11/16px; its natural 16px wrapped rows replace the initial minimum-height control rows. This is verified dev behavior; staging/production are unchanged. Source: runtime `a29db54` `_components/content-map.twig` and frontend `7a158f5` `src/content-map.js`, `src/content-map-photos.js`. The 208 fixture checks at 320/390/1024/1440px and 112 photo-layer regression checks pass; real-provider screenshots were inspected. Full frontend/font/runtime checks pass.

Further dev refinements, 2026-12-03: the footer reads View photos followed inline by the current photo count, separated by one em. Counts/status are below the map. The toolbar has balanced 12px gaps above and below when an introduction exists, retaining normal top inset without one. One stack click plans ahead to visible separation rather than stopping at intermediate zoom levels; every selected photo must stay in frame, and constrained/coincident collections expand in place if no fitting split exists. This behavior is shared with the main Places map’s hierarchy-aware planner. Expanding an offscreen location in the index pans its pin into view while preserving zoom and focus; already visible locations and closing rows do not move the map. Verified at frontend `169a541` / runtime `53943ce` with 256 real-fixture checks and 121 photo-layer checks; all selected stack photo identities are retained. No source content or deployed environment changed.

Work Hide text hides Callout/Resource and map commentary, retaining the map, place names and essential controls. Feeds and relevant Recipe/Cheat Sheet print output use plain semantic content, complete place lists and links. Disabled/deleted Resource destinations and maps with no available locations omit their component gap. Source-title inheritance resumes when the native Label override is cleared.

Verification: 93 native form/save/reopen/validation/Live Preview/fallback checks with transactional cleanup; 23 Chromium layout/interaction/fallback scenarios, including two real-provider map checks at 320/1440px; four geometry/cartography unit tests. Existing runtime/RSS/foundation checks, six-route browser/font QA and 14 Work view tests pass. This scoped verification does not establish a full assistive-technology or cross-browser audit.


Stack camera correction, 2026-12-03: the geographic-marker comparison was withdrawn after the owner clarified that the scope is fixing the existing thumbnail interaction. The dev query flag, dot/count mode and preview popup are removed. The camera now checks actual visible controls plus every selected photo coordinate, rather than requiring hidden thumbnails to fit separately. A fitting split zooms normally; constrained groups fit their full geographic extent and retain counted thumbnail stacks, instead of opening cards early or cropping away selected photos. The pre-existing expansion at the actual maximum zoom remains. This is a dev-only camera fix with no content/schema or staging/production changes. Source: frontend `1786d7a` / runtime `1ab0a58`. Verified with 68 camera checks, including a controlled 13-photo GPS scenario with viewport filtering at four widths; 24 stack unit, 256 fixture, 125 photo-layer and 17 Places hierarchy checks pass, along with build/font/local runtime QA. Inspected the real-provider before/after capture. Chromium coverage does not establish a broader browser/accessibility audit.

Location-label refinement, 2026-12-03: embedded Map pins and legend labels are A, B, C… in authored order (AA after Z), distinguishing authored places from numeric photo counts. Server-rendered labels and accessible marker names stay in sync; no-JavaScript/feed lists use alphabetic markers. No sorting or content/schema change is introduced. Dev only, at frontend `240c1db` / runtime `b4dff25`. Chromium checks at 390/1440px verify matching A–D labels, pin/legend selection and unchanged numeric photo counts; the no-JavaScript labels/list also pass. Full frontend build/font/local runtime checks pass, and the phone capture was inspected. Legend-circle follow-up at runtime `4c16445` matches the map marker’s 26px light circle, dark letter and medium 12/16px type. Expanded notes align with the title. Computed appearance/alignment checks pass at 390/1440px, and the phone rendering was inspected; build/font/local runtime QA pass.



Scoped cursor refinement, 2026-12-03: runtime `93c1d00` applies `cursor-pointer` to the Map legend summaries. Rendered cursor and click behavior, full build/font and local runtime checks pass on dev.

Real-entry context review, 2026-12-03: `/dev-test/map-contexts` compares nine unsaved native previews: Story; original left/center/right Galleries; left/center Featured Images; Work Content; recipe Overview; and Cheat Sheet Background. Original text, media, dates and alignment remain intact; maps use existing Locations except the established illustrative Stockbridge points. Layout-only regional maps are labelled clearly. The existing container rules produce stacked side/center Commentary and side-by-side map/legend in wider Story/Work/recipe/Background contexts. No production layout or interaction change is introduced. Source: runtime `7c4bf49` (`modules/content/MapContextFixtures.php`, `templates/dev-test/map-contexts.twig`) / frontend `a224250` (`scripts/qa-map-contexts.mjs`). Native preservation checks: 61, including nine unchanged authored-content table fingerprints. Browser checks: 352, covering 27 real-provider scenarios at 390/1024/1440px plus no-JavaScript/hub/404 coverage. Build/font/local runtime checks pass, and representative context captures were inspected. Dev review only; broader browser/accessibility and owner design review remain open.


### Map Panel And Spacing Refinement

Dev refinement, 2026-12-03, at runtime `7519f02` / frontend `dd01240`: the toolbar is visually centered between text and map. Its 12px gap from the text line box and 16px map gap account for the current font's visible leading; checked glyph gaps are within 1px. Headerless top inset remains 20/24px. Controls occupy their own grid row, while the wide legend panel starts at the map edge. A 12px top inset plus existing summary spacing keeps its first letter circle comfortably inside the panel.

The legend is Neutral 900, one step darker than the Neutral 800 map/header, with subtle one-pixel Neutral 800 rules between items. Native disclosures open/close with a 200ms height/opacity transition and matching chevron motion. Rapid reversals settle correctly; reduced motion skips animation. Closing content is inert and restores focus to its summary when necessary. Native no-JavaScript disclosure behavior remains, and unavailable-map/no-JavaScript legends span the component width.

Photo actions/counts overlay the bottom of the map canvas; terminal-zoom stack controls overlay directly above that line. A permanent responsive footer allowance is added to the clear map height so photo visibility does not resize the component. View photos has a trailing decorative 14px Expand icon using the shared 1.5 stroke. The count reads “N photos in view” / “1 photo in view.” Provider attribution is outside the painted component: full-width, left-aligned to its edge and separated by a fixed 6px top margin. Light-background credit text uses Neutral 600 with Neutral 950 hover and Neutral 700 focus styling. Compact 11/16px credit typography is unchanged. These rules supersede the earlier symmetric-12px toolbar observation. No content/schema or staging/production change.

Verification: 446 context checks, 256 original-fixture checks, 24 disclosure/keyboard/motion/credit-toggle checks, four geometry/cartography unit checks, four optical scenarios and full build/font/local runtime checks pass. Final real-provider wide/narrow/expanded captures were inspected. Broader browser/accessibility review remains open.


External-credit/photo-action follow-up, 2026-12-03: runtime `af2e4cb` / frontend `d9f1812` supersedes the shared-footer arrangement. Credits are outside the named map surface, while photo actions remain beneath its canvas. All 27 layout scenarios verify placement, credit gap/left edge and footer width (645 context checks). Existing legend 24/original-fixture 256, plural/singular copy, build/font/local runtime checks pass; wide/stacked captures were inspected. Dev only; broader browser/accessibility review remains open.

Expand affordance, 2026-12-03: runtime `b091841` implements the owner-selected icon while retaining the button’s accessible name and existing lightbox/focus behavior. Checks at 320/390/1440px plus full build/font/local runtime QA pass; the phone rendering was inspected. Height stabilization was still discussion only at that revision; the approved implementation below supersedes that status.


Fixed-height photo footer, 2026-12-03, dev only: the owner approved the overlay approach. A permanent footer allowance adds 60px below a 360px component width and 44px otherwise to the 330/442px clear map height. The map fills the whole frame. With photos enabled the footer covers the allowance; disabling photos reveals the underlying geography while the frame, camera, legend and credits stay steady. Loading, results, empty/error/retry and terminal-zoom stack controls do not resize the frame. Maps with photos disabled by the author retain their original height. Framing/reset, selected-place reveal and stack planning keep targets clear of the overlay; viewport queries and client filtering exclude photo coordinates hidden beneath it. Attribution retains its external 6px gap. Sources: runtime `31c3a18`, `templates/_components/content-map.twig`; frontend `e7f6531`, `src/content-map.js`, `src/content-map-photos.js`, optional bottom inset in `src/places-stacks.js`. The shared Places default inset remains zero. Four browser scenarios cover phone/narrow Commentary and wide Background, including stable loading/ready/off/singular/empty/error/retry states, lightbox focus return and terminal-zoom expansion. All 27 editorial context scenarios, existing stack/legend/photo-layer checks and build/font/local runtime QA pass. Wide on/off and phone captures were inspected. No authored-content or staging/production changes; broader browser/accessibility review remains open.

Photo visibility refinement, 2026-12-03, dev only, runtime `3460b76` / frontend `6910b84`: footer and photo thumbnails/stacks fade over 200ms with ease-out; reduced motion skips the fade. Only opacity changes, preserving geography, lettered pins and fixed map height. Departing controls become inert immediately, with text/visual cleanup deferred until the fade ends. Alpine handles visibility and footer motion; inline Tailwind starting-style/descendant utilities fade new thumbnails and override MapLibre's inline opacity only at fade endpoints. Repeat toggles reuse a successful result for up to 60 seconds at an identical viewport while a no-store request revalidates it; identical fresh results retain the existing thumbnail nodes. Lightbox interaction waits for fresh data. Demand-mode first use and moved/expired viewports still fetch normally; prefetch is not introduced. Four Chromium phone/desktop and normal/reduced-motion scenarios verify intermediate opacity, opacity-only 200ms timing, inert departures, completed cleanup, rapid reversal, stable geometry and reuse before a deliberately delayed response. Existing footer/photo-layer and build/font/runtime checks pass. No content/schema or deployed-environment changes; broader browser coverage remains open.

## Article Shell

```twig
<article class="bg-white bg-gradient-to-b from-white to-neutral-100 pt-8 pb-14 md:pt-12 bt-article bt-article-topic-{{ entryCategory.slug }} bt-article-schema-{{ entry.type }}">
  <div class="px-8 lg:container mx-auto">
    ...
  </div>
</article>
```

The post shell uses a vertical white-to-Neutral-100 gradient during the [Neutral palette trial](../foundations/color.md), spanning the full height of each post. Listing containers add a 1 px Neutral 200 divider only between adjacent articles, as described in [Stream Pages](../patterns/stream-pages.md#visual-rules). The shared post template does not add top/bottom borders to individual posts. About retains its separate Neutral 50-to-200 gradient surface.

Article classes include Area of Interest and entry type hooks:

- `bt-article-topic-photography`
- `bt-article-topic-cooking`
- `bt-article-schema-story`
- `bt-article-schema-gallery`
- `bt-article-schema-featuredImage`
- `bt-article-schema-recipe`

## Browser And Social Titles

Production correction, 2026-11-24, runtime `d27dd2e`. `_components/page-seo-title.twig` sets SEOmatic's head, Open Graph and Twitter title fields. SEOmatic retains configured site-name prefixing and escaping: head/Twitter use `Ben Tilden | …`, while Open Graph uses the page title. Work/Food/Places use their navigation names; Contact, contact confirmation and 404 use their page-role names. Authored entry SEO behavior remains separate.

Pagination is a shared section rule: the first page has no suffix; valid later pages use `— Page N`. Category listings and Archive supply native `pageInfo.currentPage` to the same helper. Food inherits this behavior when it has a second page; the currently unpaginated Work grid remains a single index. Future category sections fall back to their native title. Existing canonical/robots policy is preserved.

Seventeen public production title/social-title cases pass on Craft 5.12.3, including a real 404, first/later collection pages and existing entry-title preservation. Eighteen route/status cases and seventeen before/after metadata comparisons pass. Local Dev Mode's diagnostic 404 is distinct from the production custom template. This partial review does not refresh the whole-page review date.

## Entry Header

Local refinement, 2026-10-18: the owner restored the previous title/date presentation and placement. Desktop title/date placement remains entry-specific. A subsequent mobile refinement centers every post title/date below 768 px, independently of its entry type or listing context.

The October 18 header used a 48 px Display Black 900 title with line-height 1. The shared header uses a semantic `time` and a keyboard-focusable title link. Standalone posts use the body face for “Posted” and its date in Neutral 600, with 20 px above and 40 px below.

The shared `_components/entry-header.twig` component defaults to centering the title and date below 768 px. At `md` and above, `text-align: inherit` follows each template’s alignment. Photo-free Cooking teasers pass a left-alignment override for their centered column. Body text follows its own layout.

Listing refinement, 2026-11-22, runtime `d05d26c`. Topic streams and Archive use the recipe detail page’s compact posting date in `_components/entry-header.twig`. The body face is 14/20 px in Neutral 500, with 16 px above and 24 px below. The text reads “Posted” followed by the date in a semantic `time` element. Recipe teasers and detail pages include a “Recipe” eyebrow above the title. [Recipe content](recipe-content.md#current-interface)

Released 2026-11-22 in runtime `897d4c3`. The shared header applies the recipe detail scale to full post titles on detail pages and in topic streams and Archive. Display Black 900 is 36 px below 768 px, 40 px from 768 px, and 48 px from 1024 px. Line-height is 1.05 at each size. `overflow-wrap: anywhere` lets a long word break when it exceeds its column.

Local date trial, 2026-11-22, committed in runtime `ef7ec48`: `_components/posted-date.twig` now places **Posted** on its own line in Neutral 600/400 weight, followed by the date in Neutral 950/500 weight with a 2 px gap. Preserve the US `M d, Y` display format and semantic ISO `datetime`. Callers retain their margins, alignment and 16/24 px body or 14/20 px compact scale. The shared entry header and Work detail headers use this partial; the earlier single-line/uniform-color descriptions above are historical. This is a local trial, not a deployment. Build/content/asset/font/eight-route browser checks and the existing eight-layout header fixture at 320/390/768/1440 px passed; interactive checks covered Work, Story, Gallery, recipe detail and Cooking listing at phone/desktop sizes.

The entry’s `summary` field supplies preview/feed/SEO descriptions; omit it from the actual entry page body. Native Story/Introduction fields supply authored body text. Local Work renderers were corrected to follow this boundary; card/homepage/RSS/SEO uses remain. This rule concerns the field’s role, not identical words that an author may intentionally include in body content.

RSS production clarification, 2026-11-25: runtime `1a7650e` separates the short summary from a complete static HTML feed body. The body follows native authored fields/order, including dedicated photo/gallery media, recipe ingredients/method/notes and Cheat Sheet references when that type is available. Interactive tools receive ordinary destination links. A summary/title fallback applies only when there is no usable authored body; it is not prepended to otherwise complete content. Isolated verification and staging release `20261125161355` passed native/HTTP/content-preservation checks. The owner reported successful reader testing and approved production release `20261125165452`, which passed native/public HTTP/image/identity/preservation checks. The 24-hour observation remains pending.

Cheat Sheet release follow-up, 2026-11-25: runtime `9eb44a1` makes the [native reference model and compact print composition](../content-model/craft-structure.md#authoring-standards) available in production. Twelve seasonal monthly articles now use the format, preserving original dates, photos, source links and all source items. Guarded rendering verified full RSS reference content for all twelve; their existing hidden-from-stream flags mean the actual public feed remains byte-identical. Screen checks span 320/390/768/1440 px and no-JavaScript operation. This partial update does not refresh the whole-page review date or publish Air-frying.

Title and date placement follows the entry template and its native settings.

| Entry view | Title/date placement |
| --- | --- |
| Story | Centered within the prose-width column |
| Featured image | Centered above its media/content layout, as before |
| Gallery | Mobile: centered above photos, followed by body text. From 768 px: above centered/inline galleries, beside photos in the text column for left/right thumbnail grids |
| Recipe landing/detail | In the existing five-column introduction/header area beside the image |
| Default | Within its body header |
| About | Retains its own separate heading |
| Work detail | Centered shared section identity, project title and Posted date; Hide text centered below the date. |

Gallery headers render once in source order before photos and story text. Responsive grid placement preserves authored desktop columns; centered and inline desktop layouts retain their existing flow. Gallery-to-story spacing follows the [current spacing roles](../foundations/layout.md#spacing-and-layout-rhythm): 32 px below 768 and 48 px for stacked views above it; sidebars start at 1024. Recipe detail title links preserve their recipe URL. Category selection, body layouts, and authored alignment values remain native Craft fields.

## Article Icons

Work header follow-up, 2026-11-23, runtime `33e6292` (deployed): Work detail now includes this same component above its centered project title/date, using the project's native `areaOfInterest` Work relation and that section's `identityIcon`, title and URL. The icon/label remains one native link back to Work. No new identity style or Craft field is introduced. See [Work Hide text](buttons.md#work-hide-text-switch) for the centered below-date control. The subsequent Work index identity refinement is recorded below.

`_components/topic-identity.twig` sits above the entry-specific content layout and receives the native related category's `identityIcon`, title, and URL. The icon is 24 px mobile / 28 px desktop inside a 48/56 px Neutral 200 circle. Its Neutral 950 linework uses a fixed 1.5 px visual stroke via non-scaling geometry. The 20 px Neutral 400 label begins 10 px below the circle. The group is centered, with 40/48 px below it before the entry-specific content layout.

Icon and visible label form one topic link with a keyboard focus outline. The SVG is decorative and hidden from assistive technology. Hover darkens the label and changes the circle to Neutral 300; the label moves to Neutral 500. If no icon is selected, the visible topic link still renders. The identity group is hidden for print. The default Places icon is plain `map`, matching the supplied reference.

Local verification, 2026-10-18: photo, gallery, recipe landing, and recipe detail views passed centered topic-identity, one-header/date, 48 px title/owner-edited 16 px body date, 900-weight, and no-overflow checks at 320/390/768/1440 px. Ten native unsaved cases verify entry-specific header placement, including all six left/right/center and inline/grid gallery combinations. The restored desktop Kyoto header was visually reviewed. See [Icons](icons.md#verification-scope) for source and delivery evidence. Broader article/a11y audits below retain their earlier scope.

Owner-approved index/spacing refinement, 2026-11-23, runtime `2842975` (deployed): the Work index uses this shared centered icon/label above its native project grid, with a screen-reader H1 instead of a large visible page title. Work detail uses a tighter 24 px gap below the identity below 768 px and 32 px from 768; the index and other entry sections keep the 40/48 px default. `_components/topic-identity.twig` accepts an optional caller-owned trailing spacing class; `_work/project.twig` supplies the compact exception. Icon sizes, label style, centered title/date and below-date Hide text behavior remain unchanged.

## Topic Layout Review Fixture

`/dev-test/topic-layouts` is available in development and staging with noindex/no-store directives; other environments return 404. It pairs the current shared topic identity and title/date components with eight synthetic compositions: centered story, wide image, portrait image, galleries on the left/right/center, inline gallery, and recipe introduction.

A normal GET form chooses a native CMS topic and standard/long sample title. Each topic's `identityIcon` and title come from its category, so CP selections appear in the fixture. Jump links lead to full-width examples. Prose uses the shared Story Text renderer; media is local inline vector illustration. The layout compositions are representative visual previews, with actual native entry-setting behavior covered separately by `scripts/post-header-layout-qa.php`. Viewing the fixture saves no content.

Local verification, 2026-10-18: all eight compositions passed at 320/390/768/1440 px, including topic/title controls, centered identities, gallery-side placement, one title/date per sample, and no overflow/runtime errors. JavaScript-free form submission and invalid-choice fallback passed. The request guard passed 56 environment/path cases. Mobile and desktop right-gallery examples were visually reviewed. Sources are local uncommitted runtime/frontend changes; no deployment claimed.

## Prose Blocks

Editorial table adoption, 2026-10-21, committed locally in runtime `4f5f7fb`: regular article Text tables now use the approved [Editorial style](tables.md#editorial), shared with recipe Overview through `_matrix/text.twig`. Body cells use 16/24 px type and 10 px vertical padding, column headings use 14/20 px, row labels use medium weight, open tables omit their closing rule, and a preceding heading has a 20 px external gap. The renderer preserves authored columns, merged cells, captions and horizontal scrolling. Ordinary paragraphs, lists, drop caps and media rendering retain their existing treatment; structured ingredient/reference/nutrition tables remain in their specialized recipe renderer. Native before/after comparisons and required local release QA pass. This is a local adoption, not a production release.

The Text renderer retains one `bt-text` prose wrapper and its existing table controller/template. Inside that wrapper, the Captioned image implementation renders markup and nested entries deliberately:

```twig
{% include '_components/text-content' with {
  textValue: block.text,
  ownerEntry: ownerEntry ?? entry ?? null,
  isListing: isListing ?? false,
  prioritizeFirstImage: isFirstBlock ?? false,
} only %}
```

Scoped local source update, 2026-10-04: website `cad9448` on `codex/ckeditor-captioned-image` processes complete rich-text markup through Typogrify once using collision-safe placeholders for embedded entries. Independently rendered [Captioned image](captioned-image.md) HTML is inserted afterward. This preserves authored order and blockquote, list-item, and table-cell structure, alongside existing Drop cap, table, list, and code treatment. The owner page and listing context are explicit viewer inputs. This observation does not establish a staging or production release; the overall review date remains unchanged.

## Preview Images

Stream/listing preview images use a fallback chain:

1. Preview Image
2. Recipe Main Image
3. Featured Image block image
4. Gallery block first image
5. First image found in story blocks

Preview images use `optimizedThumbnails` when present and fall back to native URLs when needed.

Local discovery update, 2026-10-04: `modules/content/Images.php` includes enabled Captioned image entries within Text in the existing Story fallback, after the explicit sources above. It follows referenced entries in authored order rather than traversing arbitrary nested fields.

## Captions

Existing gallery, featured-image, and recipe captions use Neutral 600 body text during the palette trial. Their details use 12 px Micro type in Slate 600, with uppercase tracking and spacing below the caption.

```twig
<div class="text-neutral-600 text-base mt-2.5 max-w-md leading-none px-8 md:px-0">
  {{ image.caption }}
  {% if image.details %}
    <div class="font-micro text-xs uppercase tracking-wide text-neutral-600 mt-2">{{ image.details }}</div>
  {% endif %}
</div>
```

The matrix and recipe templates use inline utilities for details; the unused `bt-image-details` definition is removed. Visible caption/detail text remains separate from image alt text.

Captioned image figures use standard article width, natural image proportions, Neutral 600 captions, and smaller normal-case credit/details text. Both placement fields preserve line breaks and wrap long words. Blank overrides inherit asset caption/details; independent Hide caption and Hide credit / details switches suppress either value for this placement. The article viewer receives those same resolved values. The 2026-10-05 credit switch extends the scoped 2026-10-04 implementation without changing the legacy detail typography shown above.

Scoped source review, 2026-09-28: the date, SVG, caption/detail, and rich-text changes were inspected in uncommitted website changes above `b1cf61e` and frontend changes above `f3f709f`. The stored drop-cap content hook is retained and styled by inline wrapper utilities; see [Typography](../foundations/typography.md#drop-cap). Local Chromium checks at 320/390/1280 px verified 12 px dates, solid photography/cooking icons, hover fills, and actual drop caps. Image/recipe details and the other three SVG variants remain source-only verification; matching detail metadata was absent from the sampled live fields. See [Accessibility](../accessibility/index.md#color-and-contrast) for the scoped result. Broader article audit questions below remain open.

Captioned image production follow-up, 2026-10-05: website `bdb5b4f` is active in release `20261005152908`, including this Text renderer, bounded media discovery, and independent caption/credit hiding. Fresh native configuration and 48 production-safe unsaved rendering/discovery assertions passed. Public RSS, responsive routes, existing viewer focus return, and delivery checks passed; broader browser/editor warning limits are retained in [Captioned Image verification](captioned-image.md#review-evidence). This is a scoped update; the page's overall review date remains unchanged.

## Audit Notes

| Finding | Status |
| --- | --- |
| `bt-article` is the dominant shell for posts and content streams. | Observed |
| Topic and schema hooks are reliable implementation anchors: `bt-article-topic-*`, `bt-article-schema-*`. | Observed |
| The shared shell is not used by contact/form content. | Needs decision |
| Templates now include image alt fallbacks, but asset-native alt coverage is still incomplete. | Needs content cleanup |
| The [Personal Index mobile navigation](navigation.md) is a named modal and adds no navigation heading; the previous `Posts` heading remains removed. | Scoped source update, 2026-09-28 |

## Related Pages

- [Matrix Blocks](matrix-blocks.md) describes the content assembled inside the article shell.
- [Stream Pages](../patterns/stream-pages.md) shows how articles form listing pages.
- [Assets & Media](../content-model/assets-media.md) and [Content QA](../operations/content-qa.md) cover image metadata and preview fallback checks.

Scoped size refinement, 2026-10-18: the owner requested a smaller topic identity. Runtime changes committed locally at `5199269` reduce circle, glyph, and label together; the fixed 1.5 px stroke, 10 px internal gap, 40/48 px following space, colors, entry-specific title/date layouts, gradient, and between-post borders are retained. The shared component supplies public posts and both review fixtures.

Commit record, 2026-10-18: the responsive Gallery reading-order/spacing changes and shared mobile title/date centering are committed locally in runtime `be1a8a2`, with browser checks in frontend `8f4da56`. Earlier dated uncommitted descriptions refer to verification time. No push or deployment was performed.


Production follow-up, 2026-10-21: runtime `4f5f7fb` is deployed and source-verified, including shared Editorial tables in regular articles and recipe Overview, the open Measurement-list edge, and the refined metadata inset with single-time handling. Public CSS bytes match the commit. Live page/browser and deployed-server QA pass; that stylesheet passes all 28 native dev route/viewport comparisons at 320/390/768/1440 px, plus keyboard scrolling, caption positioning, resize focus and print checks. Specialized recipe table styles remain intact. Production has no recipe entries; fixtures remain on dev and no production demo content was added. Earlier local-only checkpoints above are historical. Cross-browser and screen-reader audits remain outside this verification. See the [table adoption receipt](../assets/reports/article-editorial-adoption-2026-10-21.json).

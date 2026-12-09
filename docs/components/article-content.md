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
  - bentilden.com/scripts/qa/post-header-layout-qa.php
  - bentilden.com/templates/dev-test/topic-layouts.twig
  - bentilden.com/frontend/scripts/qa/qa-topic-layouts-browser.mjs
  - bentilden.com/templates/_components/entry-preview-image.twig
  - bentilden.com/templates/_matrix/text.twig
  - bentilden.com/templates/_components/content.twig
  - bentilden.com/frontend/src/js/work/work-content-flow.js
  - bentilden.com/templates/_components/text-content.twig
  - bentilden.com/templates/_partials/entry/captionedImage.twig
  - bentilden.com/modules/content/Images.php
  - bentilden.com/modules/content/EditorialSchema.php
  - bentilden.com/modules/content/Editorial.php
  - bentilden.com/templates/_components/callout.twig
  - bentilden.com/templates/_components/resource.twig
  - bentilden.com/templates/_components/content-map.twig
  - bentilden.com/frontend/src/js/maps/content-map.js
  - bentilden.com/templates/svg/photography.twig
  - bentilden.com/templates/svg/cooking.twig
  - bentilden.com/templates/_matrix/featuredImageMedia.twig
  - bentilden.com/frontend/src/css/components/site.css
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

## Editorial Components

Released and reviewed on 2026-12-03: Callout, Resource and Map are native CKEditor embeds in Content, Work Content and Commentary. Existing Gallery/Featured Image media composition, image-size restrictions and the separate roles of short recipe/reference fields are retained. This production release supersedes the earlier development-only status.

| Component | Authoring | Reader treatment |
| --- | --- | --- |
| Callout | Note/Tip, optional `componentHeading`, bounded `calloutText` with emphasis, links and lists. No media or recursive embeds. | Border-free Neutral 200 inset, 20/24px padding, 12px label, 18px heading and 16/26px body. |
| Resource | Native `resourceLink` to a Post, website or Asset, optional Label title override; `resourceSummarySource` selects Source/Custom/None and reveals `resourceSummary` only for Custom. | Editorial reference in the prose column: quiet Neutral 300 rules, contextual label, Standard 20/27.5px title and 16/26px summary with a 4px gap. |
| Map | Optional `componentHeading`/`mapIntroduction`; ordered `mapPlaces` entries relate `mapLocation` to local `mapPlaceNote`. Shared Locations own `locationPosition` and optional `locationWebsite`. | Square-edged Neutral 800 map/header and padded Neutral 900 legend; restrained grayscale geography, lettered pins and one place index. Container queries place the legend beside a wide map and beneath a narrow one. |

Maps can use Content's wider measure while staying inside a Commentary column. Resource follows the available prose width. Recipe Overview's ordinary prose overrides exclude editorial embeds. Work Hide text hides Callout/Resource and map commentary while retaining the map, place names and controls. Feed and relevant Recipe/Cheat Sheet print output use semantic text, full place lists and ordinary links. Missing/disabled Resource destinations and maps with no available places omit their component gap; clearing a Resource Label override restores its source title.

### Annotated Image

Production release, 2026-12-06: runtime `cfc0edf` deploys Annotated image, Image Hotspots 3.1.0 and the recipe-centering correction. Four additive fields and two entry types preserve existing authored content and native identities. The guard explicitly installs the native plugin before applying the additive configuration; Composer/YAML alone are insufficient. Native plugin/schema checks cover all six editor contexts. Development fixtures remain blocked on production, and no example content is published by the release. The earlier development records below describe implementation and testing history.

Scoped addition, 2026-12-04: **Annotated image** is implemented on dev in Content, Work Content and Commentary, including Story, Work project, Recipe Overview, Cheat Sheet Background and supporting Gallery/Featured Image text. Initially limited to development; the production release above supersedes that boundary.

The complete proportional image carries small numbered markers, followed by an optional caption/asset metadata and a visible ordered list of notes. Notes remain below the image at all widths. Markers use a 28px Neutral 950 circle with white text/border inside a 44px link target; a 24px perimeter protects targets at image edges. Note numbers use Neutral 200 circles; short rich text uses 16px type and relaxed leading. Focus uses Neutral 700 outlines. The component can expand to 64rem within its parent, while narrower commentary constrains it naturally.

`annotatedImageAsset` selects the image; `annotationNotes` owns ordered native Image note entries with `annotationText` and normalized `annotationPosition`. Captions reuse Asset/Custom/None and the existing conditional override. Image Hotspots supplies a per-note visual picker. Save the image/component once, reopen, then use **Set hotspot position**, click or drag and choose **Done**. Reordering changes visible numbers without detaching text from its point. Review every placement after replacing or editing the source image.

Both markers and notes derive from the same ordered enabled collection. Marker links target unique IDs per rendered occurrence, including repeated entries and hidden print copies. Notes are always readable without hover or JavaScript. Work's Hide text retains the explanatory notes as part of the annotated figure. Missing images omit the figure; incomplete draft notes are omitted until complete, and publishing requires complete enabled notes.

Sources: dev runtime `modules/content/{AnnotatedImage,AnnotatedImageSchema,AnnotationPositionField,AnnotationPositionAsset,AnnotatedImageFixtures}.php`, its focused CP adapter and `_components/annotated-image.twig`; native configuration and dependency lock in runtime `fc53ec4`, with frontend QA `ba0120c`. Local `/dev-test/annotated-image` exercises all six contexts using existing assets without saving content. Native rollback checks and real nested-editor save/reopen/Live Preview are verified; Chromium checks at 390/1440px cover image proportions, edge targets, independent anchors, Work Hide text, keyboard focus and no-JavaScript reading. [Browser verification evidence](../assets/reports/annotated-images-dev-2026-12-04.json). Full cross-browser and assistive-technology audits remain outside this verification.

Centering correction on dev, 2026-12-05: runtime `1f375e1` / frontend QA `7bb11a4` preserve Annotated image figures' own centering within recipe Overview by excluding them from the legacy figure margin reset. Image, caption and notes form one centered group; note paragraphs remain left-aligned. Whole-component alignment is checked against the available column in all six contexts at 390/1440/1920px. The new assertion reproduces the old recipe failure and passes after the fix. [19-case verification](../assets/reports/annotated-images-centering-dev-2026-12-05.json). The production release above includes this correction.

### Map Controls And Photo Layer

The joined toolbar above the map contains Photos, zoom out/in and Reset map, with consistent 44px targets. Photos is an icon-and-label pressed button. The toolbar has a 12px gap from an introduction's line box and 16px to the map, balancing visible text leading; headerless top inset remains 20/24px. The wide legend starts at the map's top edge. Letter circles are A, B, C… in authored order, distinct from numeric photo counts. Nearby place targets separate with small geographic leaders. Opening a legend place centers it at its saved Location zoom; closing a row leaves the camera alone. Reset map restores the overview.

The legend uses Neutral 900, 12px top padding, subtle one-pixel Neutral 800 dividers and pointer cursors on actionable summaries. Notes and chevrons transition over 200ms; reduced motion skips the animation. Rapid reversals settle cleanly, and closing content becomes inert with focus returned to its summary when needed. Open map is a secondary Neutral 400 link with a muted thin underline and trailing external-link icon. Native lists/links remain readable without JavaScript or when the provider is unavailable.

Released map refinement, 2026-12-03: optional Website links share Open map’s secondary styling, external-link icon, hover/focus treatment and responsive target heights. Legend focus uses `locationPosition.zoom`, clamped to map limits; missing zoom retains the current level. It centers above the fixed photo footer, takes 350ms and skips animation for reduced motion. Photo visibility is preserved while results/counts update for the focused viewport. Source: runtime `75088e8`, frontend `de0fbd0`; `_components/content-map.twig` and `src/content-map.js`. Targeted phone/desktop checks verify native saved zooms, centering, closing, Reset map, photos and matching external-link styles; CI and deployed runtime/smoke checks pass.

New-tab follow-up, 2026-12-03: Open map and Website retain their external-link treatment and open separate tabs with `noopener`; accessible names announce the new tab. Dev phone/desktop activation checks preserve the original story and selected note. Released in runtime `195ba05`; the production template hash and public homepage response are verified.

Pin focus follow-up, 2026-12-03: selecting a lettered map pin now uses the same saved Location zoom and centering as opening its legend row. Both controls keep the camera steady when closing the selected note. Source: runtime `1ab66c1`, frontend `474afa7`. Dev checks pass with normal/reduced motion at 390/1440px; production browser checks verify the actual bundle hash, identical pin/legend framing, steady closing, photo mode and Reset map.

Released stack lightboxes, 2026-12-03: embedded-map stack clicks open only that stack’s deduplicated photos in the shared lightbox. Camera, markers, selected place, photo state and map dimensions remain unchanged; closing returns focus to the stack. Accessible names announce the count/lightbox and dialog popup. Main Places retains its existing zoom/expansion policy. The owner approved this after the dev trial. Source: runtime `c26ffd9`, frontend `de8b378`; `src/{content-map-photos,places-stacks}.js`. Production’s actual bundle hash and browser behavior are verified at 390/1440px: exact stack collections, unchanged camera/selection/photo state, keyboard/focus return and unchanged main Places behavior. CI passed; `fc7c7b2` is an identical-content deployment retry.

Each Map's Area photos option offers Do not show, Show on demand or Show by default. Photos add to the curated places rather than replacing them. The layer follows the current visible area and uses the same thumbnail/stack presentation and shared lightbox as Places. Each stack opens its own photo collection without zooming, moving the map or expanding cards. The collection size matches the displayed stack count. The separate main Places map retains its existing stack interactions.

View photos opens the shared lightbox and restores focus on close. It has a decorative 14px Expand icon and shares a line with “N photos in view” / “1 photo in view,” separated by one em. The line overlays the bottom of a fixed map frame: 330/442px clear map height plus a permanent 60px footer allowance below a 360px component width, otherwise 44px. Hiding photos reveals geography in that extra space without changing frame height or camera position. Author-disabled photos retain the original clear height. Loading/results/empty/error/retry share the fixed row. Framing, selected-place reveal and photo-count bounds respect the covered area.

Footer and thumbnail visibility use an opacity-only 200ms ease-out fade, skipped for reduced motion. Departing controls become inert immediately and are removed after the fade. A recent successful result can reappear immediately for an identical viewport, while a fresh no-store request revalidates it; identical responses preserve thumbnail nodes. Reuse is limited to 60 seconds, and the lightbox action waits for fresh data. First-use, moved and expired viewports load normally; demand mode does not prefetch.

Provider attribution is outside the painted component, full-width, flush left and separated by a fixed 6px gap. It retains compact 11/16px wrapping, Neutral 600 text, Neutral 950 hover and Neutral 700 focus styling.

Scoped verification: production runtime `7ed15c4`, staging `5c6ffca`, frontend source `786c466`. Sources include the listed editorial schema/validation/Twig files and `src/{content-map,content-map-photos,map-disclosure,photo-map-marker,places-stacks}.js`. Native editor/save/reopen/validation/Live Preview/feed/print checks pass in an isolated rehearsal. Deployed source, schema and content-preservation checks pass on each environment. Phone and desktop browser checks exercise unsaved native components, actual public photo data, the lightbox, legend and fixed-height behavior; build/font and deployed release checks also pass. Existing content is unchanged. Chromium coverage does not establish a full cross-browser or assistive-technology audit.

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

A normal GET form chooses a native CMS topic and standard/long sample title. Each topic's `identityIcon` and title come from its category, so CP selections appear in the fixture. Jump links lead to full-width examples. Prose uses the shared Story Text renderer; media is local inline vector illustration. The layout compositions are representative visual previews, with actual native entry-setting behavior covered separately by `scripts/qa/post-header-layout-qa.php`. Viewing the fixture saves no content.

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

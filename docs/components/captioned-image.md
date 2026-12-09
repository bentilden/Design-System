---
title: Captioned Image
type: component
status: observed
source_of_truth: observed production code
audience:
  - design
  - development
  - content
source:
  - bentilden.com/config/project/fields/text--446b3f75-5307-4018-a570-55c1023929f8.yaml
  - bentilden.com/config/project/entryTypes/captionedImage--11339bcd-cf2d-4620-b627-1f5c92f9ff46.yaml
  - bentilden.com/config/project/fields/captionedImageAsset--a8b3744c-5b0e-4c7f-b363-6b2d539954ec.yaml
  - bentilden.com/modules/content/ImagePresentationSchema.php
  - bentilden.com/modules/content/ImageHasDateConditionRule.php
  - bentilden.com/scripts/qa/image-presentation-qa.php
  - bentilden.com/templates/_matrix/text.twig
  - bentilden.com/templates/_components/content.twig
  - bentilden.com/modules/content/CompositionSchema.php
  - bentilden.com/templates/_components/text-content.twig
  - bentilden.com/templates/_partials/entry/captionedImage.twig
  - bentilden.com/templates/_components/responsive-image.twig
  - bentilden.com/templates/_components/photo-viewer-item.twig
  - bentilden.com/templates/feed.rss.twig
  - bentilden.com/modules/content/Images.php
  - bentilden.com/modules/places/Payload.php
  - bentilden.com/templates/_components/entry-social-image.twig
  - bentilden.com/templates/dev-test/captioned-image.twig
  - bentilden.com/scripts/qa/content-images-qa.php
dependencies:
  - Craft CKEditor
  - ImageOptimize
  - Alpine.js
  - shared photo viewer
accessibility:
  reviewed: false
  notes: Native alt text, semantic figure/caption markup, and ordinary image links are present; this is not a full accessibility audit.
environments:
  observed:
    - dev
    - staging
    - production
owner: Documentation owner
created: 2026-10-04
last_reviewed: 2026-10-04
review_status: needs audit
---

# Captioned Image

Production confirmation, 2026-12-01: runtime `f4f3683` and frontend `88dda62` deploy the CKEditor Content/Commentary foundation and editor-control follow-up to staging and production. The toolbar groups writing, lists/structure, Image/Video/content insertion, formatting, and code/search/source/fullscreen; fullscreen is last. Drop cap paragraph follows Paragraph, Image has one insertion route, and Video supports uploads or YouTube/Vimeo in full Content contexts. Call to Action and clearer media handles retain native identities. Cheat Sheet Background uses Content (including existing photos); Preview Image remains separate metadata. Both environments passed native migration/source checks and phone/desktop/no-JavaScript browser checks with their own content preserved. This supersedes earlier development-only qualifications for these changes; dated observations keep their original scope. Source: native Project Config, `modules/content/CompositionRelease.php`, shared content/Video templates and frontend Work content flow.

Legacy-image qualification, 2026-12-02: the body-field migration preserves ordinary HTML images inside former Text blocks; it does not convert them into native Captioned image entries. Native image-entry mode applies to new Image insertions/uploads. Older placements therefore remain readable but do not expose the native caption/credit/size form until converted. Production editor inspection confirms this case; no legacy-image conversion was performed during the investigation. Source: runtime `f4f3683`, `scripts/retained/ckeditor-foundation.php`, and installed CKEditor Image insertion code. A later conversion must preserve asset identity, order, alt text, captions, links and display width, including differences from inherited asset metadata.

Legacy-image upgrade implementation, 2026-12-02: development now converts simple legacy image figures into native Captioned image entries, preserving their existing assets, order, display width and alternative text. The Image form adds optional placement alternative-text controls and independent date visibility; default behavior for existing native images is unchanged. Runtime `7a391f0` is verified in production release `20261202150252`; development is also complete. This supersedes the earlier investigation's deferred-conversion status for those environments. Actual production article/feed/editor checks and phone/desktop tests with and without JavaScript pass. Staging was not changed by this follow-up.

## Development Content Profiles

Scoped development implementation, 2026-12-01, runtime `210528a` and frontend `278a1e0`: one Captioned image entry type now supports **Small**, **Text width**, **Wide**, and **Page width** in Story Content, Work Content, Recipe Overview and Cheat Sheet Background. Native field conditions expose Size only in the standard and Work Content editors. Maximum widths are 24 rem, the existing prose measure, 64 rem, and the available page container; images retain proportions and shrink to fit narrow screens. Gallery/Featured Image Commentary retains its existing illustration width, including images pasted with a larger stored size. Caption/credit/alt/viewer ownership is unchanged.

Development insertion follow-up, 2026-12-01, runtime `9f892a8` / frontend `a50a198`: the **Image** toolbar and Captioned image menu shortcut create the exact same native entry and expose the same caption/credit/hide/size controls. Image opens the asset picker first and supports multiple assets; the menu opens a single blank placement form first. The duplicate menu shortcut is now hidden. The native Captioned image entry stays in the allowed-type list, preserving Image creation, paste and existing content. Source: `modules/content/Composition.php`, installed CKEditor Image controller/Entries UI; effective native configs and transactional save/reopen verified.

The surrounding body is now one CKEditor document with embedded entries in these development contexts. Standard and Work editor labels both read **Content**; the gallery/photo accompaniment is **Commentary**. About, recipe instructions and Reference content retain their prior capabilities. This section describes development only; it does not establish a staging or production rollout. Native forms/draft save/reopen and Chromium at 390/1440 px were verified; physical drag/drop, Safari, physical devices and assistive technology were not re-audited. See [Article Content](article-content.md#development-ckeditor-bodies).

Captioned image inserts one editorial image into [Story Text](matrix-blocks.md#embedded-captioned-images). The Text editor retains its existing **Image** button. Native nested-entry image mode creates one placement per selected asset; multiple selected images become separate entries in order, rather than a gallery. It is implemented in development, staging, and production.

## Authoring Contract

| Control | Meaning |
| --- | --- |
| Image | Required single image from Content Images, the existing `photos` volume. |
| Size | Small, Text width, Wide or Page width in Content/Work Content. Commentary and recipe steps retain Text width. |
| Caption | Asset caption / Custom / None. |
| Custom caption | Plain text, shown only with Custom. Hidden text is retained when switching modes. |
| Credit / details | Asset credit/details / Custom / None, independently of Caption. Custom is available even when the asset has no credit. |
| Custom credit / details | Plain text, shown only with Custom; hidden values are retained. |
| Decorative image | Intentionally uses empty alt text. Default off, inheriting the asset's alternative text. |
| Hide date taken | Shown only when the selected asset has a resolved date. Suppresses it in article, viewer and feed; default off. |

Scoped implementation, 2026-12-02: runtime `4751402` on dev; production `9b1d920` / `20261202164717`. Eight active fields replace the previous nine-control layout, with four–six normally visible and custom text inputs appearing on demand. Native Craft conditions provide the visibility; a related-asset condition uses the same date resolver as the article and viewer. Existing caption, credit, decorative-alt and date choices are explicitly mapped without editing shared assets. Production is active with native configuration fully applied, preserved placement values and 144 identical old/new article/feed rendering comparisons. A read-only authenticated image-form inspection confirms the deployed controls. Native transactional tests cover mode changes, hidden-text retention, save/reopen, decorative alt and asset-date conditions; an authenticated dev browser mode-switch test was unavailable. Twelve production browser cases pass at phone/desktop sizes with/without JavaScript, including loaded images, alt consistency and viewer behavior.

Editor cards derive their title and thumbnail from the asset. The image picker and uploads use the owning entry’s Content Images folder. Native asset Alternative Text is the default accessibility source, with the existing asset-title/file-name fallback. Decorative image replaces that text with an intentionally empty value consistently in the article, viewer and RSS; otherwise edit descriptive alt text on the shared asset. Alt text never becomes a visible caption. [Entry image folders](../content-model/assets-media.md#upload-paths)

Caption and credit are placement metadata: editing them does not alter the asset or another use of it. Caption, credit and date visibility controls work independently in article, viewer, and RSS output. Hiding both text fields retains Date taken independently when available unless Hide date taken is also enabled; `figcaption` is omitted only when caption, date and details are all absent. The image and native alt text remain. Shared asset edits still affect every use. There are no placement crop, alignment, arbitrary width, or location controls.

## Rendering Contract

Text markup and entries retain authored order. Typogrify processes the complete rich-text markup once using collision-safe placeholders; independently rendered component HTML is inserted afterward. Images therefore retain their authored blockquote, list-item, or table-cell structure, while placement captions remain untouched by typography. The component renders its own semantic `figure` and optional `figcaption`. Existing text typography, Drop cap, code, lists, and the single table-enhancement template remain. Legacy ordinary image markup stays supported without conversion on editor load. The separate legacy-image upgrade handles reviewed Post body placements; older secondary-field/recovery markup remains compatible.

Images use the shared responsive-image component, native dimensions, eager/priority behavior for the first prioritized image, and lazy loading elsewhere. Standard article width and natural proportions preserve graphic artwork. Captions and normal-case credit/details preserve line breaks and wrap long words.

An ordinary image link opens the shared viewer with the resolved placement caption/credit, source fallback, and explicit parent-page title/URL and listing context. Native entry rendering can walk the owner chain when the page was not supplied; a nested Text block is not treated as the public Post. Image links remain usable without JavaScript and on modified clicks.

RSS uses the same wrapper-preserving process with feed typography, absolute image URLs, and escaped figure/caption HTML, without Alpine controls or editor-card titles. Caption/credit source modes, date visibility and decorative alternative text match article output. A blank Custom value outputs no text; Asset explicitly inherits metadata.

RSS production review, 2026-11-25: runtime `1a7650e` preserves these placement rules while selecting existing full-proportion public display variants for feed images. Static full-content rendering now covers dedicated photos, complete gallery sequences, recipe methods and reference content as well as embedded Captioned images. Missing native Asset transform references preserve their stored public fallback URL. Isolated checks, offline RSS validation and static desktop/phone previews passed. Staging release `20261125161355` also passed native/HTTP/image/content-preservation checks; the owner subsequently reported successful reader testing and approved production release `20261125165452`, which passed native/public HTTP/image/identity/preservation checks. The 24-hour observation remains pending.

## Discovery Contract

One bounded helper follows enabled, referenced **Story Text → Captioned image** entries in content order. Listing previews, Homepage inheritance, social-image fallback, and content QA retain existing Preview Image, recipe Main Image, Featured Image, and Gallery precedence before this Story fallback. Missing, disabled, trashed, and unreferenced entries/images are omitted.

Places keeps its live, visible photography-Post/category and public `photos` volume rules. Design-only Posts remain excluded; an illustration in an eligible photography Post still qualifies as content from that Post. Eligible unlocated images may enter Mosaic, while Map requires an existing usable asset location. Global Places viewer captions/details remain asset-based because those collections deduplicate assets across placements.

## Review Evidence

Source review, 2026-10-04: inspected the files listed above in website `cad9448` on branch `codex/ckeditor-captioned-image`. Native project configuration is applied locally. The dev/staging-only fixture `/dev-test/captioned-image` exercises inherited, overridden, and hidden captions, repeated assets, mixed prose, tables, and feed output through the actual renderer without saving entries. This documentation records local implementation; staging and production release verification remain separate. Authenticated local tests cover single/batch insertion, placement metadata, legacy markup, card operations, draft save/reopen and rendered Preview, replacement, and native modal/editor file uploads. Anonymous HTTP checks establish article/OG/Twitter/RSS output. Targeted Chromium checks at desktop/320/390 px establish responsive containment, caption wrapping, keyboard activation/focus return, modified clicks, and usable image links without JavaScript. Existing content and native-alt fingerprints remain unchanged after test cleanup. Physical drag/drop, restricted-role UI (no local nonadmin accounts/groups), Safari, physical devices, and assistive technology remain unverified.

Scoped local rendering correction, 2026-10-04: `cad9448` preserves wrappers spanning embedded entries. Unsaved native Entry/FieldData fixtures passed all six blockquote/list/table cases in article and feed modes, including deliberately colliding authored comments; the existing 21 rendering checks also passed. The full 65-check discovery/rendering suite and HTTP/browser checks passed after this correction. `scripts/qa/content-images-qa.php` includes read-only feed regressions for these wrappers. Native new-Post upload, draft save/reopen, and rendered Preview also passed, and the temporary content and test session were cleaned. These checks establish local behavior only.

Credit/staging follow-up, 2026-10-05: website `bdb5b4f` adds the independent Hide credit / details switch with default off. All four visibility combinations passed local save/reopen, Preview, actual viewer UI/data, and feed functional checks; native sidebar submissions still emitted overlapping-submit warnings, so this is not a warning-free CP pass. Actual local article/RSS checks passed 35 assertions. Staging release `20261005141751` matches all changed source hashes, reports the intended native field/layout configuration, and passed 72 server rendering/discovery/persistence checks with complete fixture cleanup and preserved existing content.

Staging browser verification, 2026-10-05: public rendering passed 10 Chromium assertions and targeted keyboard/link behavior passed five, including desktop and 320/390 px containment, caption wrapping, focus return, modified clicks, and usable image links without JavaScript. All four visibility combinations passed 16 native save/reopen, actual Preview, viewer UI/data, and feed functional assertions. Six additional native editor functional assertions passed for the Content Images selector, single/batch insertion, save/reopen identity/order, new-placement defaults, and deletion. Disposable entries were removed and existing content/asset/native-alt fingerprints remained unchanged.

The same native sidebar/parent overlapping-submit warnings occurred; a warning-free CP pass is not claimed. Staging uploads/automatic-alt generation, restricted roles, physical drag/drop, Safari, physical devices, and assistive technology remain unverified; earlier native upload evidence is local. Production remains unchanged.

Production release verification, 2026-10-05: website `bdb5b4f` is active in production release `20261005152908`. All 33 changed source hashes match the staged implementation; fresh native field/layout settings passed 7/7 with no pending configuration or migrations. The production-safe unsaved rendering/discovery suite passed 48/48, and actual RSS XML, desktop/320/390 px public routes, existing shared-viewer focus return, asset delivery, and route/header checks passed. Existing production content, image relations, native alt text, and storage/volume identity remained unchanged apart from the Content Images display name. Production CMS content was not saved, imported, uploaded, or deleted.

The four-route browser/font run loaded all 48 declared Helvetica Now faces per route, but its console audit and a focused Archive rerun reported a third-party Google advertising-quality request blocked by loopback address-space/CORS policy. This remains an explicit browser limitation. Production editor interactions were not repeated; staging is the functional authoring evidence with native save warnings. Broader accessibility/device/upload limits above remain.

## Related Pages

- [Assets & Media](../content-model/assets-media.md) defines content/chrome ownership, upload paths, and shared asset metadata.
- [Article Content](article-content.md) supplies the surrounding prose and media presentation.
- [Galleries](galleries.md#unified-photo-viewer) documents the shared viewer.
- [Places](../patterns/places.md#which-photos-appear) documents collection eligibility and location behavior.


## Local Date Taken Refinement

Scoped local update, 2026-10-25, uncommitted: article and feed captions reuse `_components/photo-caption.twig`. Caption is followed by a smaller line containing resolved Date taken and remaining credit/details, separated by a middle dot when both exist. Dates use the same native asset fields and metadata fallback as the viewer, preserving exact, month/year, year-only or approximate precision. Approximate wording has no fabricated datetime. Placement hide-caption and hide-credit continue to suppress only their respective text; they do not hide Date taken. With both text fields hidden, a date-only figcaption remains if a date is available. No caption wrapper appears when all three are absent. Existing override, escaping and authored line-break rules are unchanged. The existing 48 content-image checks and 14 focused caption checks pass locally; production is unchanged.


Production confirmation, 2026-10-25: the Date taken refinement is deployed in runtime `12176aa` with frontend `97c89cf`. Native production configuration and 12 live browser cases at 390px/1440px passed, including date precision, agreement with viewer information, caption wrapping and unchanged dense grids. This supersedes the local-only deployment status above.

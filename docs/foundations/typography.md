---
title: Typography
type: foundation
status: observed
source_of_truth: observed production code
audience:
  - design
  - development
  - content
source:
  - bentilden.com/frontend/src/css/bentilden.css
  - bentilden.com/frontend/src/css/elements/type.css
  - bentilden.com/frontend/src/fonts/inter/inter.css
  - bentilden.com/templates/_layout.twig
  - bentilden.com/templates/_components/entry-header.twig
  - bentilden.com/templates/_matrix/text.twig
  - bentilden.com/templates/_matrix/featuredImageMedia.twig
classes:
  - font-sans
  - font-display
  - font-micro
  - text-xs
  - bt-dropcap
accessibility:
  reviewed: false
  notes: Metadata and drop-cap source changes are recorded below; broader heading and assistive-technology review remains separate.
owner: Documentation owner
created: 2026-06-06
last_reviewed: 2026-06-06
review_status: needs audit
---

# Typography

Production confirmation, 2026-12-01: runtime `f4f3683` and frontend `88dda62` deploy the CKEditor Content/Commentary foundation and editor-control follow-up to staging and production. The toolbar groups writing, lists/structure, Image/Video/content insertion, formatting, and code/search/source/fullscreen; fullscreen is last. Drop cap paragraph follows Paragraph, Image has one insertion route, and Video supports uploads or YouTube/Vimeo in full Content contexts. Call to Action and clearer media handles retain native identities. Cheat Sheet Background uses Content (including existing photos); Preview Image remains separate metadata. Both environments passed native migration/source checks and phone/desktop/no-JavaScript browser checks with their own content preserved. This supersedes earlier development-only qualifications for these changes; dated observations keep their original scope. Source: native Project Config, `modules/content/CompositionRelease.php`, shared content/Video templates and frontend Work content flow.

Inter is the website typeface for text, display and compact metadata. It was deployed and verified on 2026-10-20, preserving the existing style and lighter homepage statement.

## Font Families

| Role | Tailwind token | Font family |
| --- | --- | --- |
| Body | `font-sans` | `InterVariable`, then Arial and system sans fallbacks |
| Display | `font-display` | `InterVariable`, default weight 900 |
| Metadata | `font-micro` | `InterVariable`, default weight 500 |
| Code | n/a | System monospace stack |

!!! note "Webfont licensing"
    The website self-hosts complete Inter variable fonts under the SIL Open Font License. The Interface Field Guide retains licensed Helvetica Now webfont files from `https://cdn.bentilden.com/fonts/helvetica-now/`. The documentation uses Text for prose, Display for headings, and Micro for navigation, metadata, and interface labels.

## Current Typography Rules

Owner decisions, 2026-11-22/23; deployed 2026-11-23 in runtime `c79f3a7`:

| Role | Standard | Scope / intentional exception |
| --- | --- | --- |
| Entry and ordinary page H1 | Inter 900, normal tracking, 1.05 leading; 36 px below 768 px, 40 px from 768 px, 48 px from 1024 px. | Shared `_components/entry-title.twig`; standard entry header, Work detail and Contact. Caller controls placement, spacing and links. |
| Uppercase label | Inter 500, 12 px, 0.1em tracking (`font-micro text-xs uppercase tracking-widest`). | Entry/homepage eyebrows, Next project and headed recipe Step labels. Sentence-case control text retains normal tracking. |
| Compact photo-info label | Inter 500, 11 px, 0.05em tracking. | Explicit dense-viewer exception in `_components/photo-viewer.twig`. |
| Print label | 8.5 pt, bold, 0.14em tracking. | Separate print-output exception; it does not set the screen-label style. |
| Homepage statement | Inter 100, 44/66/88 px, 1.06 leading, −0.0125em tracking. | Owner-confirmed editorial exception, preserved. |

Homepage production update, 2026-11-26: runtime `87b6ac9` deploys the approved [homepage evolution](../patterns/homepage.md#homepage-evolution), reducing the statement to 44/56/72 px and setting opening padding to 21 px. Inter 100, leading and tracking remain. This supersedes the preceding homepage sizes in the table.

Owner acceptance, 2026-11-23: use the existing **16 px page photo caption**, Inter regular, snug 1.375 line height (22 px) and Neutral 600. The shared `_components/photo-caption.twig` owns this role. Work markup removes its former 14 px override, and embedded recipe photos inherit the same component size. Recipe table captions, secondary credits/date information and the compact full-screen viewer remain separate roles. No authored Work captions were added. The guarded comparison retains the previous 14 px option as a labeled reference. These changes are included in the same production release.

Verification, 2026-11-23: 14 local browser cases passed, including title styles on Contact, Work index/detail and a standard photo entry at 390/800/1280 px, plus shared and embedded recipe captions at 16 px. All 12 corresponding production title/caption cases passed after activation. Public CSS matched the committed build and route/header smoke passed; the guarded comparison returns 404 in production. Local release content/asset/build/font/route checks also passed. Source: `_components/entry-title.twig`, `_components/entry-header.twig`, `_work/index.twig`, `_work/project.twig`, `contact.twig`, `_home/{photography,work,cooking}.twig`, `_entry-content/recipe/page.twig`, and `dev-test/caption-typography.twig`. [Release workflow](https://github.com/bentilden/bentilden.com/actions/runs/45257835258). This scoped addition does not refresh the whole-page review date; historical sections below retain their original evidence.

Owner-approved index refinement, 2026-11-23, runtime `2842975` (deployed): the Work index replaces its large page-title style with the shared centered section icon/label above the grid. The native category title remains screen-reader-only for the named region. Work detail titles retain the standard H1 role above. Source: `_work/index.twig` and shared `_components/topic-identity.twig`.

## Preview Title And Summary Sets

Owner-approved implementation, 2026-11-24, runtime `c3b955d`, deployed in combined release `417ae70` after the dependency fix. The owner requested two or three reusable sets chosen by context:

| Set | Title size / line height | Summary size / line height | Title-to-summary gap | Context |
| --- | --- | --- | --- | --- |
| Compact | 18 / 24.75 px | 14 / 22.75 px | 4 px | Supporting homepage Work rows, secondary Food links, and photo previews with descriptions. |
| Standard | 20 / 27.5 px | 16 / 26 px | 4 px | Work index, lead and ordinary homepage Work cards, and equal Food cards. |
| Featured | 24 / 30 px | 16 / 26 px | 12 px | The lead Food item in the feature/list layout; reserve for an editorial lead. |

Owner refinement, 2026-11-24: Compact and Standard now use 4 px after the initial 8 px and intermediate 6 px title-to-summary gap trials; Featured retains 12 px. The final 4 px spacing is included in runtime `c3b955d`.

All three use Inter: titles 500 and Neutral 950; summaries 400 and Neutral 600; normal tracking, natural wrapping with long-word containment, and a 65ch maximum summary measure. All three summary sets use `text-pretty` for more considered line breaks where supported. These sizes remain stable across breakpoints; choose a set by the item's role rather than the viewport or HTML heading level. A smaller set is not a workaround for long copy. Omit absent summaries without retaining their gap.

`templates/_components/preview-type.twig` owns the inline Tailwind title/summary utilities. Callers retain native content fields and their contextual layout. Ordinary stacked image/title cards use a 12 px attachment; image/text rows retain their horizontal layout. Title-only photography captions and Recently Added links remain separate roles; photography with descriptions uses Compact. Entry titles, page photo captions, section headings and Next project are separate roles too.

Source: `_work/card.twig`, `_home/{work,cooking,photography}.twig`. Local checks cover 80 title/summary comparisons across current routes and unsaved native homepage variants at 320/390/768/1280 px, including exact sizes, line heights, weights, tracking, gaps, family and no page overflow. All 96 existing responsive homepage checks and two-route release content/asset/build/font/browser QA pass. The mobile Work section capture was visually reviewed. Final local follow-up passes 24 current-page comparisons at the same widths with the approved 4 px gaps and pretty wrapping. These observations establish local Chromium behavior, not production or physical-device coverage; the whole-page review date is unchanged.

Production closeout, 2026-11-24: the combined release `417ae70` includes all three sets, 4 px Compact/Standard gaps, 12 px Featured gap and pretty-wrapped summaries. Public CSS/JS match that commit, and all twelve live homepage/Work comparisons pass at 390/1280 px. [Homepage](https://www.bentilden.com/) and [Work index](https://www.bentilden.com/design) use the documented sets. [Production CI](https://github.com/bentilden/bentilden.com/actions/runs/45451316864) and the combined release verification passed; the earlier dependency blocker is resolved.

## Link Underlines

Owner instruction, 2026-11-23; deployed in runtime `2ac664b`: use a fixed **1.5 px underline at every font size**. The shared `_layout.twig` applies inline Tailwind decoration-thickness utilities to anchors and their descendants, including nested linked headings. Navigation and next-project templates remove their former 1 px / 2 px overrides. Existing underline visibility, offsets, colors and interaction states are retained.

Local Chromium verification passed 17 route/state/viewport checks at 390 and 1280 px, including the mobile menu, active navigation, prose contexts, Work card hover and large next-project title hover. All inspected link labels compute to 1.5 px, with text sizes spanning 12–48 px. Six-route local release QA also passed content/assets/build/font/browser checks. This scoped rule does not refresh the whole-page review date.

Production verification, 2026-11-23: all 17 corresponding mobile/desktop route/state checks pass without runtime errors. The normal public page contains the shared rule; public CSS/JS hashes match runtime `2ac664b`. Work index/detail browser/font checks and public route/header smoke also pass. [Release workflow](https://github.com/bentilden/bentilden.com/actions/runs/45332891124) succeeded.

## Helvetica Baseline Inventory

Scoped source verification, 2026-10-20: `bentilden.com-css/src/elements/type.css` declares all 48 supplied WOFF2 faces, each with its own upright or italic file. The current weight mappings are:

| Weight | Name | Text | Display | Micro |
| ---: | --- | :---: | :---: | :---: |
| 250 | Hairline | — | Yes | — |
| 275 | Thin | Yes | Yes | — |
| 300 | Extra Light | Yes | Yes | Yes |
| 325 | Light | Yes | Yes | Yes |
| 400 | Regular | Yes | Yes | Yes |
| 500 | Medium | Yes | Yes | Yes |
| 700 | Bold | Yes | Yes | Yes |
| 800 | Extra Bold | Yes | Yes | Yes |
| 900 | Black | Yes | Yes | — |
| 950 | Extra Black | — | Yes | — |

Every supplied Helvetica weight has a matching true italic. There is no supplied Helvetica 600/Semibold face. The lighter values reflect this site's explicit CSS mappings: `font-hairline` 250, `font-thin` 275, `font-extralight` 300 and `font-light` 325. `font-normal`, `font-medium`, `font-bold`, `font-extrabold` and `font-black` select 400/500/700/800/900; `font-extrablack` and `font-display` select 950 in the development Helvetica comparison and 900 in the current Inter default. `font-micro` sets 500. The baseline inventory describes the retained original files; it does not limit Inter’s continuous weight range.

## Inter Default

Scoped production review, 2026-10-20: runtime `deb1475` and frontend `9abf647` make Inter the default across environments, verified in production release `20261021005556`. The previous dev-only Inter gate is removed. Only the `?typeface=helvetica` comparison requires Craft `dev`; other environments always use the source Inter profile. Production uses the same complete vendor files as the local comparison.

Complete upright and true-italic variable WOFF2 files preserve weight 100–900, optical size 14–32, character variants, stylistic sets, alternate figures, fractions and other original OpenType features. Automatic optical sizing is enabled and synthesis is disabled. Optional features remain available rather than being globally activated; tabular-number utilities continue to apply. Inter has no dedicated Micro drawing. Frontend `src/fonts/inter/` owns the full files and SIL Open Font License; builds copy them unchanged to runtime `web/assets/fonts/inter/`.

The homepage statement uses `font-home-statement`, backed by `--font-weight-home-statement: 100`. This visually matches the finer strokes of the live Helvetica Display Thin 275 more closely than Inter 275. The dev Helvetica comparison restores 275 for this role. Other `font-thin` uses retain 275. Section headings stay 800, post titles 900 and prose 400. Default ExtraBlack is 900. Sizes, leading, tracking, colors and alignment are retained, with natural family-specific wrapping. Viewer/map chrome inherit the selected family.

Local Chromium verified 24 route/width comparisons at 320/390/1440 px, allowing only statement 275 → 100 and ExtraBlack 950 → 900 weight differences. Both full served-font hashes, native intermediate weights/italics, tabular figures and viewer inheritance passed. All 95 homepage checks and generic font/browser checks passed. Desktop/phone specimens were compared with the live Helvetica treatment. Previous trial checks cover navigation, recipes and viewer interactions; those suites were not repeated for the default/statement follow-up. This does not establish improved page speed, universal reading quality or new cross-browser/accessibility coverage. Production verification additionally passed twelve route/width observations, both complete WOFF2 hashes/MIME/cache headers, native variable italics, viewer inheritance, four generic browser routes, and all 99 homepage checks. The whole-page review date is retained.

### Font Loading Cost

[Measurement receipt and method](../assets/reports/inter-font-loading-2026-10-20.json). Scoped measurement, 2026-10-20: full deployed Inter files reduce naturally used WOFF2 requests but increase cold payload versus the preceding Helvetica setup. Homepage is 267,100 → 352,240 bytes (5 → 1 files); an italic-using article is 253,472 → 740,216 bytes (5 → 2); settled Places is 145,948 → 352,240 bytes (3 → 1). These are the complete vendor files, preserving the original features and variable axes. Inter also uses a small face-declaration stylesheet.

A controlled Chromium comparison restored the preceding runtime `fa04576` CSS/font selection inside the browser against Inter `deb1475` / frontend `9abf647`, retaining normal font origins and browser caching. Five alternating samples per page/profile/network/cache state cover 80 Homepage/article visits. At simulated 4 Mbps / 150 ms / 4× CPU, median cold font-download windows were 1.14 → 1.36 seconds on Homepage and 0.89 → 2.12 seconds on the article. Unthrottled desktop differences were 8/16 ms. All warm visits transferred zero font bytes in both profiles. Whole-page/field speed, physical-device, other-browser, LCP and CLS results are not established; the map is a separate settled-payload observation. No font optimization or site change was applied during this measurement.

## Type Roles

### Article Title

```html
<h1 class="font-display font-black text-5xl mb-3 leading-none">
  <a href="{{ url }}">{{ title }}</a>
</h1>
```

Use the display face for entry titles and major editorial headings. Keep line-height tight.

The [post-title weight chosen on 2026-10-17](../components/article-content.md#entry-header) uses `font-black` (900) in the shared entry header; the current Inter `font-display` default is 900 (950 in the development Helvetica comparison). A 2026-10-20 production browser spot check confirmed 900 on `/recipe-search-engine`; the original undeployed marker no longer describes that sampled route.

### Metadata

```html
<p class="font-micro text-xs uppercase tracking-widest text-slate-600 mt-4 mb-8">
  Posted {{ postDate | date('M d, Y') }}
</p>
```

Local refinement, 2026-10-18: the owner restored entry-specific title/date placement. The Micro date example above records the preceding styling. Post titles use Display Black 900 at 48 px with inherited letter spacing. Subsequent manual edits changed publication dates to normal body Text at 16 px with the Posted prefix, 20 px top margin, and 40 px bottom margin. The current local palette trial uses Neutral 600 for these dates. The intervening 60/72 px title, tightened tracking, and normal-case date experiment is superseded. Placement follows the entry layout. Subsequent mobile refinement centers every post title/date below 768 px through the shared header; desktop text alignment is inherited from the entry layout. The topic icon/label stays centered above it. See [Entry Header](../components/article-content.md#entry-header).

Local date trial, 2026-11-22, runtime `ef7ec48` (committed locally, unpublished): entry headers now stack a normal-weight Neutral 600 **Posted** label above the medium-weight Neutral 950 date with a 2 px gap. The shared `_components/posted-date.twig` retains US `M d, Y`, semantic `time`, caller alignment and 16/24 px body or 14/20 px compact scale. This supersedes the preceding single-line date styling for the local checkout only. See [Entry Header](../components/article-content.md#entry-header) for source and verification scope.

Use the Micro family at 12 px (`text-xs`) with Slate 600 for compact metadata and image details; shared post dates use the Text exception above. Uppercase tracking provides the quiet metadata treatment without relying on a very small size or pale foreground.

### Prose

```html
<div class="bt-text max-w-prose prose prose-p:leading-relaxed prose-li:my-1">
  {{ block.text|typogrify }}
</div>
```

Long-form content uses Tailwind Typography with `max-w-prose` to keep line length readable.

## Drop Cap

Development follow-up, 2026-12-01, runtime `9f892a8` / frontend `a50a198`: **Drop cap paragraph** is a block-dropdown preset immediately after Paragraph, replacing the sole Styles menu option. It converts to a paragraph with `bt-dropcap`; existing markup needs no content migration. Paragraphs inside lists/quotes remain eligible, but the outer list/quote/heading never receives this preset. Current inline selectors explicitly target `p.bt-dropcap` in both legacy Text and Content wrappers. Installed-CKEditor editing, native save/reopen, and 390/1440 Chromium checks passed. Recipe Overview retains its existing normal-sized initial override.

The author-supplied `bt-dropcap` class remains a content hook in stored rich text. Its styling is applied by inline descendant utilities on the `_matrix/text.twig` wrapper, so existing content needs no migration.

```html
<div class="bt-text max-w-prose prose [&_p.bt-dropcap]:first-letter:text-[5.25em] [&_p.bt-dropcap]:first-letter:leading-[0.9] [&_p.bt-dropcap]:first-letter:font-bold [&_p.bt-dropcap]:first-letter:text-neutral-500 [&_p.bt-dropcap]:first-letter:mr-3 [&_p.bt-dropcap]:first-letter:float-left">
  ...
</div>
```

Use the hook only on narrative openings. The bold Neutral 500 letter uses `5.25em` with `0.9` line-height, scaling to the surrounding prose. With the sampled 16 px body text, this computes to 84 px type and a 75.6 px line box. The float and 12 px right spacing wrap body text around the initial. In the current local trial, the former negative 12 px bottom margin is removed. Firefox also receives a 0.1em top margin through a `supports-[-moz-appearance:none]` descendant utility; the owner reports the reviewed Firefox example now looks fixed; broader Firefox coverage remains unverified.

Scoped source review, 2026-09-28: uncommitted changes above website `b1cf61e` and frontend `f3f709f` update shared/listing dates, matrix/recipe image details, and the rich-text wrapper. The unused `.bt-datePublished`, `.bt-image-details`, and `.bt-dropcap` CSS definitions are removed; stored `bt-dropcap` content hooks remain supported by the template. Local Chromium checks at 320/390/1280 px verified the 12 px dates and large drop caps. Date contrast is 6.15–7.25:1 across the article gradient endpoints; actual drop-cap background samples measured 4.21–4.40:1. Image/recipe details remain source-only verification because the sampled live fields had no matching metadata. The earlier page review date is retained because unrelated type and heading behavior was not re-audited.

Scoped alignment refinement, 2026-09-28: the inline rich-text wrapper replaces the earlier fixed 90 px / unit line-height treatment with the relative size and tighter line-height above. Local Chromium checks at 320/390/1280 px found no overflow; visual inspection at 390 px showed the glyph top aligned with the first text line and its bottom at the third-line baseline. The earlier contrast checks retain their original scope. The implementation agent also reviewed before/after crops at all three widths, and the coordinating agent inspected the 320/390 px results. These checks do not establish cross-browser, physical-device, or assistive-technology coverage.

Scoped Firefox investigation, 2026-10-18: the owner reports that the drop cap on `/recipe-search-engine` no longer spans three text lines in Firefox. Runtime `be1a8a2` retains the 5.25em / 0.9 / -12 px floated-first-letter geometry; recent post-header changes did not alter it. Chromium checks at 390/1280 px still show three-line wrapping, including a temporary zero-bottom-margin experiment. Firefox automation could not initialize in the local macOS environment, so neither reproduction nor a Firefox fix is established. Mozilla's [first-letter sizing discussion](https://bugzilla.mozilla.org/show_bug.cgi?id=290125) supports float/margin sensitivity as a candidate mechanism, not proof of a current browser defect. Verify the zero-margin alternative in actual Firefox before changing the shared styling.

Owner-authorized margin trial, 2026-10-18: local uncommitted runtime changes above `be1a8a2` remove the negative first-letter bottom-margin utility from the shared Text renderer. Chromium 148 and WebKit 26.4 paragraph screenshots and character positions were identical before/after within each engine on four real posts and two fixtures at 390/1280 px (24 route/width/engine comparisons). The 84 px font, 0.9 line-height, color and right spacing are retained. This is a local review trial; it does not yet establish a Firefox fix or a deployment.

Firefox alignment follow-up, 2026-10-18: the owner’s follow-up screenshot shows three lines wrapping after margin removal, but the initial remains above the adjoining text’s cap height. A local trial adds `supports-[-moz-appearance:none]:[&_.bt-dropcap]:first-letter:mt-[0.1em]` (about 8.4 px at the current 84 px size). The compiled rule is enclosed in `@supports ((-moz-appearance:none))`; Chromium and WebKit do not match that condition. A bounded attempt to start an isolated visible Firefox window also failed locally, so the adjustment requires owner Firefox review rather than being marked verified.

Owner Firefox review, 2026-10-18: after the 0.1em top-margin adjustment, the owner reported that `/recipe-search-engine` looks fixed. This supplies a visual spot check of the reported example; the earlier automated Firefox startup limitation and broader verification limits remain. The change is local and uncommitted.

Commit record, 2026-10-18: the owner approved and requested committing the drop-cap correction, now saved locally in runtime `9df63e7`. Earlier uncommitted/trial descriptions record the state at verification time. Owner Firefox confirmation and the unchanged Chromium/WebKit comparisons retain their separate scopes. No push or deployment was performed.

---
title: Navigation
type: component
status: observed
source_of_truth: observed dev code
audience:
  - design
  - development
  - content
source:
  - bentilden.com/templates/_layout.twig
  - bentilden.com/templates/_components/global-header.twig
  - bentilden.com/templates/_components/global-header-nav-primary.twig
  - bentilden.com/templates/_components/global-header-nav-mobile.twig
  - bentilden.com/templates/_components/global-footer.twig
  - bentilden.com/templates/_places/index.twig
  - bentilden.com/templates/_places/view-navigation.twig
  - bentilden.com/templates/_components/segmented-control.twig
  - bentilden.com/templates/_components/scroll-separation.twig
  - bentilden.com/frontend/src/js/shared/scroll-separation.js
  - bentilden.com/templates/category.twig
  - bentilden.com/frontend/src/js/places/places.js
dependencies:
  - Alpine.js
accessibility:
  reviewed: false
  notes: The approved Personal Index mobile overlay uses modal semantics and Alpine focus trapping; source and rendered checks are recorded below.
owner: Documentation owner
created: 2026-06-06
last_reviewed: 2026-09-28
review_status: needs audit
---

# Navigation

## Shared Section Modes — Production 2026-12-01

Verified production runtime `d866bfe`, frontend source `19ff042`: Work offers Portfolio/Posts, Food Explore/Posts, Places Map/Mosaic/Posts. Desktop controls straddle the global-header/content boundary without an extra section title. On phones, one section row contains the title/icon and horizontally centered control. Map/Mosaic retain toolbar clearance; Posts across all sections share white desktop spacing with the additional 10px gap. Places location pills can use the available toolbar width. Food has no landing-page jump menu.

Work/Food progressively enhance native view links with Alpine in-place switching; URL/history, selected state and retained panel/filter/carousel state follow the active view. Loading/failure is announced, a failed request retains the current panel with native fallback, and direct/no-JavaScript links and numbered pagination stay native. Places keeps its reactive views. Section controls layer above expanded Work artwork, which layers above the ordinary global header/content; dialogs retain their existing higher layers. Sources: `category.twig`, `_components/{section-view-navigation,segmented-control}.twig`, `_places/index.twig`, `src/section-browser.js`. Live desktop/emulated-phone release checks pass; these do not establish physical-device or screen-reader coverage. Earlier local/staging notes below are historical for the released behavior.


Local interface-icon standardization, 2026-10-17: the touched icons now use the shared [Lucide 1.5-stroke component](icons.md). The development/staging context fixture preserves previous glyphs for review; this change has not been deployed.

Global navigation pairs a compact signature with ordinary links and stable header dimensions. The Personal Index mobile follow-up approved and deployed on 2026-09-28 opens a full-screen overlay above the stationary page. It supersedes the initial compact inline disclosure; earlier implementation and verification records retain their historical scope.

## Control Target Follow-Up

Deployed 2026-11-23, runtime `ae3f1a2`: pagination puts padding on each native link, with 44 px targets, visible focus, semantic current-page output and a wrapping list. Its existing destinations, page range and Places `view=posts` parameters remain. Mobile footer destinations/RSS also gain 44 px targets with separation; desktop footer spacing remains compact. See [control sizes and alignment](buttons.md#control-sizes-and-alignment).

The expanded **no-JavaScript mobile header scrolls with the page**, so it cannot cover pagination or leave too little space for a full target in landscape. That November 23 release retained sticky positioning for enhanced mobile and desktop headers; the local November 24 refinement below supersedes that positioning. The existing 30 navigation cases passed for the release, and the native Places pagination case passed at 390 × 844, 667 × 375 and 1280 × 900.

## Destination Icons

Approved local update, 2026-10-18: the four main section links show small Lucide icons from the linked content record's optional `identityIcon`. Initial choices are Home `house`, Places `map`, Food `cooking-pot`, and Work `pen-tool`. About and Contact remain text-only. Desktop icons are 18 px; primary mobile icons are 22 px. Shared stroke is 1.5, with the existing text color, labels, current-state treatment, and hit targets retained.

The existing four custom-URL nodes are linked to their Homepage/category records during explicit content setup; their IDs, labels, order, custom attributes, and enabled states remain. Twig batch-loads linked elements and children and reads `node.element.identityIcon`; it does not infer an icon from a URL or menu label. See [Icons](icons.md) for CP ownership and lightweight delivery.

Source: uncommitted `_components/global-header*.twig` and `modules/identityicons/Seed.php` above runtime `0221ddc`. All 27 existing local navigation checks passed, including responsive fit, current states, focus, no-JavaScript links, and Places geometry. No production deployment of this change is claimed.

## Reusable Segmented Control

Scoped actual-dev refinement, 2026-11-30: the inner segment span uses `w-full` to fill the complete link target, including short labels constrained by the 44px minimum width. This prevents inset selected backgrounds or interrupted joined dividers without changing the outer control geometry. On desktop the selector's midpoint meets the main-content edge: half above and half over the content. The header has no extra desktop reserve; actual Places Map/Mosaic supply 24px white clearance before their tools to preserve the existing toolbars/canvas and keep them clear of the selector. Posts has no extra clearance. Mobile identity/control row geometry is retained. Native before/after rectangle checks and navigation/overlay checks pass locally. Source: `_components/{segmented-control,global-header}.twig`, `_places/index.twig`, `category.twig`. No publication.


Actual local implementation, 2026-11-30, uncommitted source in `global-header.twig`, `global-header-nav-mobile.twig`, `_places/view-navigation.twig` and `_components/section-view-navigation.twig`: Work/Food/Places indexes use a single 56px mobile section row below the ordinary 80px header. The native icon/title sits left; the view selector is page-centered with its vertical centre aligned to the title. At 320px, 12px row insets and compact labels keep the three Places choices clear of the title; insets become 24px from 375px. Links retain 44px minimum width/height. At desktop widths, the local title is hidden, the control straddles the existing global-header bottom rule, and its centreline now coincides with the main-content boundary. Places retains the former 24px white clearance only in Map/Mosaic so their toolbars remain untouched and unobscured; Posts matches Work/Food whitespace. No additional desktop title row or sticky section band is introduced. This supersedes earlier mobile Places clearance measurements below. Places still uses its reactive teleport; its no-JavaScript links use explicit positioning. Do not apply display:contents to noscript: when JavaScript is enabled its raw fallback text must stay hidden. Local browser/overlay/no-JavaScript checks pass; not deployed.


Local section modes, 2026-11-30, uncommitted runtime source: Work (`/design`) offers **Portfolio / Posts**; Food (`/cooking`) offers **Explore / Posts**. Posts is last, as in Places' Map/Mosaic/Posts. `_components/section-view-navigation.twig` calls the shared control at the same header-boundary position as Places, including its existing mobile clearance and reserved space. `category.twig` owns native destinations and selected state. Work/Food enhance their native links with in-place Alpine view switching: first use fetches the native alternate content panel, then both live panels are retained. Selected `aria-current`, URL/history and document title follow the active view. Keyboard, modified clicks, direct URLs and no-JavaScript links remain native; numbered pagination remains page navigation. Places retains its existing reactive views. A page-level browsing mode is separate from category filters and controls selecting contents within a view. No production release is claimed.


Local extraction, 2026-10-17: `_components/segmented-control.twig` owns the link-based segmented control used by [Places](../patterns/places.md#navigation-and-views). Pass an accessible `label`, ordered `options` with `value`, `label`, and `url`, and a `currentValue`. Each option remains a native link; the selected link receives `aria-current="page"`. Use it for navigation between views with real destinations.

Local reuse, 2026-10-20: [Recipe content](recipe-content.md) uses this same component for navigation within one article. Its optional `compact: true` setting reduces label padding below `md` (6 px per side below 375 px; 8 px from 375 px), retains 20 px desktop padding, and keeps labels on one line. Defaults for Places are unchanged. Caller-provided Alpine actions and `aria-current` bindings manage local section state; real link destinations remain usable without JavaScript. This is uncommitted dev work, not a production release.


```twig
{% include '_components/segmented-control' with {
    label: 'Collection views',
    options: [
        { value: 'grid', label: 'Grid', url: url('collection') },
        { value: 'list', label: 'List', url: url('collection', {view: 'list'}) }
    ],
    currentValue: 'grid'
} only %}
```

The default outer placement is `inline-block`. Optional `controlClass` supplies placement classes. The component uses a shared rounded Neutral 300 outline, adjoining segments with square internal edges and Neutral 300 dividers, a light Neutral 200 selected fill with Neutral 900 text, Neutral 100 inactive hover, and focus outlines (local phone-review correction below). Only the outside corners are rounded; fills reach the outline without an inset gap. Helvetica Now remains; the current local Neutral palette is documented in [Color](../foundations/color.md). The outline and separators establish the [standard border role](../foundations/color.md#border-and-divider-rules), recorded on 2026-10-20; focus uses Neutral 700. `shellAttributes` can add a hook to the decorative shell. An option's optional `attributes` map supports template-authored Alpine bindings within an ancestor's `x-data`; the component owns its `href`, static `aria-current`, and link classes. Attribute values and labels are escaped through Craft/Twig. Keep executable bindings and attribute names in trusted templates.

`_places/view-navigation.twig` supplies the Map/Mosaic/Posts URLs, header placement, shell hook, and existing Alpine `setView()`/current-state bindings. Both the teleported interface and the no-JavaScript header fallback use this adapter. Local uncommitted source above website `cf236e0` was checked at 390/1280 px: rendered element trees, attributes, geometry, and control screenshots matched the pre-extraction baseline exactly. These checks describe the local refactor, not a deployment.

Style follow-up, 2026-10-17: the owner supplied a joined Today/7d/30d/calendar reference and requested its visual treatment with the site's existing typography/colors and horizontal rules on both sides. The shared control now uses the adjoining treatment described above; the Places adapter keeps its header placement and rule clearance. Mobile links remain 44 px high with 36 px fills within a 38 px shell; desktop links/fills are 32 px within a 34 px shell. This supersedes the earlier inset-segment geometry below. The calendar icon is specific to the reference's date function and is not part of the Places view options. Initial verification was local; production publication is recorded below.

Production publication, 2026-10-17: website `afdb26e` contains the extracted control, Places adapter, and CSS generated in isolation from frontend `71265a1`; frontend `9cd9d62` updates the existing navigation geometry checks. Both CI runs succeeded. All 11 focused production navigation checks passed in the final run, covering keyboard switching, hover, target sizes, scrolling, overlay geometry, and no-JavaScript links. The first case in an earlier run encountered the old fill height during cutover; the full rerun passed. Public CSS and main JavaScript hashes match the runtime commit. This is Chromium/emulated viewport evidence, not Safari, physical-device, or screen-reader verification.

Phone-review correction, 2026-10-17: after reviewing the deployed control on a phone, the owner found the selected region too dark. Local uncommitted `_components/segmented-control.twig` now uses Slate 200 with Slate 900 text, and a lighter Slate 100 inactive hover so hover and selection remain distinct. Joined borders, dimensions, fonts, focus outlines, and horizontal rules are unchanged. All 11 focused local navigation cases passed; direct computed-color checks passed at 390/1280 px. This supersedes the dark selection for the local preview; the production record above describes the earlier release.

Connected-rule trial, 2026-10-17: the owner requested that the side lines meet the selector. The local Places adapter removes its `px-1.5` surround padding, bringing the existing header rule directly to both shell edges. The shared control, softer selection, and dimensions are unchanged. This is a local preview, not a deployment.

Local mobile-spacing adjustment, 2026-10-18: runtime `138898f` adds `pb-2` to the mobile header only when Places views are present. This gives Map, Mosaic, and Posts 8 px more clearance above the segmented control; its connected side rules move with it. The mobile header becomes 88 px high while the signature/Menu positions, 44 px control targets, and 32 px reserve below remain unchanged. Desktop stays at 96 px with its existing 24 px reserve. Sixteen local Chromium before/after layout samples across 390/767/768/1280 px verified the three Places views and an unchanged About page; all nine focused Places navigation checks passed. Frontend `2ec0082` updates the existing mobile geometry expectation. This is committed locally, with no deployment claimed.


Local reusable treatment, 2026-10-21: [Scroll Separation](../patterns/scroll-separation.md) adds an opt-in wrapper around this component for sticky navigation with content scrolling beneath it. It owns the matching cover, horizontal rules and two-layer shadow, with a shared observer for conditional visibility. Recipes are its first caller; ordinary controls and Places retain their existing treatment. Use the wrapper rather than copying recipe shadow markup.

## Desktop Header

Place the signature at the left and the navigation at the right. At the `md` breakpoint (768 px) and above, the header is 96 px high and the signature is 160 px wide. Keep both dimensions stable as the visitor scrolls. Use a subtle separating rule and underline for the current destination; avoid raised or filled navigation chips. The header contains no portrait. Its Slate 50 surface and 1 px `border-slate-300/70` lower rule replace the previous blurred surface and scroll-triggered shadow. The primary links and About/Contact are separated by a 40 px gap at `md` and a 56 px gap at `lg`, without a vertical separator.

## CMS Navigation Contract

The Craft `globalHeader` navigation nodes own labels, order, and destinations. The reviewed set is **All posts, Places, Food, Work, About, Contact**. These labels are content and must not be replaced with a hardcoded list in the templates. In particular, Food and Work remain the labels even though their underlying category identities are cooking and design.

Preserve navigation URLs while normalizing the existing photography destination to **Places** at `/photography`, which opens Map by default. The shared header builds the primary and secondary link groups once, using each node’s exact `current` state for `aria-current="page"`. Local refinement, 2026-11-22: entries also keep their native Area of Interest active, using `aria-current="location"` for the parent section. The shared header resolves `entry.areaOfInterest` once and matches that entry or its structural ancestors to the linked CMS destination; labels, paths and entry types are not hardcoded into a section list. Use the same ordered destinations on desktop and mobile.

## Mobile Personal Index

The mobile header remains 80 px high, including its 1 px `border-slate-300/70` lower rule. Its identity row uses 24 px gutters, a 135 px signature, and a visible **Menu** control. Opening Menu places a Slate 50 overlay above the stationary page. The overlay repeats the signature in an 80 px header and provides a visible **Close** control. Menu and Close use 16 px medium-weight labels, with a 20 px Menu icon and a 24 px Close X; both targets remain at least 44 px high. It contains no avatar, bottom tagline, or additional navigation heading.

Primary links use 25 px labels in ruled rows at least 58 px high with 24 px side gutters. About/Contact form a smaller 17 px group below. Ordinary labels use regular weight; the current destination uses medium weight and a solid dot, 7 px for primary links and 5 px for secondary links, alongside `aria-current="page"`. Both dots sit immediately after their label with an 8 px gap; the primary dot moves 2 px below vertical center for optical alignment, while the secondary dot stays centered. Hover can darken and underline the text but adds no background fill. The mockup's alternative Current label and filled active row are not part of this implementation.

Alpine teleports the named `role="dialog"`, `aria-modal="true"` overlay to the body. Menu exposes `aria-haspopup="dialog"`, `aria-expanded`, and `aria-controls`. The closed overlay stays hidden; opening focuses Close and uses `x-trap.inert.noscroll.noreturn` to contain focus, isolate the background with `aria-hidden`, and lock page scrolling. Alpine's `.inert` modifier here does not set the native `inert` attribute. Explicit Close/Escape dismissal restores Menu focus without scrolling. Crossing into the desktop breakpoint closes the overlay and returns focus to the visible desktop home link; `pageshow` resets it without requesting focus. Following a destination closes without restoring the old trigger.

Section-state refinement, 2026-11-22: the desktop underline and mobile medium-weight/dot treatment apply to both exact pages and a current parent section. A recipe or food Story marks Food, a project marks Work, and a Places post marks Places. Section index pages retain `aria-current="page"`; deeper entries use `location`. The same Twig-derived state serves the desktop header, mobile overlay and no-JavaScript fallback. Source: local runtime `99e1787` and frontend navigation QA `4c6bd4f`, pending production verification. Existing navigation cases and new detail/query/no-JavaScript regression cases were checked locally; the initial new mobile case was corrected to wait for normal page loading before opening the menu.

The overlay's links scroll internally on short screens while its header remains available. A `noscript` copy keeps the same destinations available as inline navigation, with the inactive Menu toggle hidden. Its scrollable fallback uses `calc(100dvh - 6.5rem)`, or `calc(100dvh - 8.5rem)` on Places to reserve the extra 32 px below it. These source observations require the rendered verification recorded below.

## Page Boundary

Production update, 2026-11-25: runtime `f06de0f` deploys the scrolling header and viewport-top section controls described here, following protected staging verification. It contains the scoped header change from `5a6198f`; the source and QA are published in frontend `88ec252`. This supersedes the local-only status of that refinement below, not unrelated historical review limits.

Local owner-requested refinement, 2026-11-24: the global header scrolls with the document at every width, with or without JavaScript. Its shared wrapper is `relative`, before the growing main-content container, and adds no artificial content offset. The separate mobile dialog remains fixed to the viewport while open, retaining focus trapping, background isolation and scroll locking. Its Menu trigger is available when the visitor returns to the top. The old `scrolledFromTop` state and window-scroll listener remain removed.

Source: runtime `5a6198f` (`_components/global-header.twig` and related templates/assets), with frontend navigation/Places behavior and QA in `9cb8d72`. Local Chromium navigation checks cover header scrolling at 320/390/767/768/1024/1440 px, menu behavior, active sections, Places switcher scrolling and native fallback navigation. Related Places and recipe controls now stick at the viewport top without reserving space for the global header. This is local review, not a deployment.

## Places Destination

Production update, 2026-09-28: the three-view Places header and associated toolbar/map refinements are deployed at website `acacd8adf66f2651b086411d63588b7a9e3ee962` / frontend `8fae64919e3e29f3f1b68bd6e1576f3c9fd7d78d`; all 27 production navigation cases passed. The [Places release note](../patterns/places.md) records the broader verification status. Earlier trial and two-view review paragraphs retain their historical scope.

The category retains its existing `photography` identity and topic hooks. Posts is the complete chronological category stream. Map | Mosaic | Posts straddles the global header’s lower rule and, in the local November 24 refinement, scrolls away with that header. It retains its own “Places views” navigation label and real links, separate from the CMS destination list. The old in-page row and long Slate 200 line are removed. See [Places](../patterns/places.md#navigation-and-views) for source and verification status.

The desktop/mobile identity bars remain 96/80 px with 24/32 px below them on Places, yielding occupied stacks of 120/112 px. The joined-style follow-up retains actual 44 px mobile links while using 36 px colored fills inside a separate 38 px visual shell. From `md`, links/fills are 32 px and the shell is 34 px. The shell ignores pointer input; focus belongs to the full link target. The shared wrapper owns the Alpine menu state. In the Personal Index follow-up, the Places slot retains its space beneath the modal; it no longer collapses when Menu opens. The same view-link partial supplies the Alpine-teleported control and the no-JavaScript fallback beneath the expanded header. Other destinations do not receive this slot or its extra height.

On Places only, `pb-4` within the fixed-height mobile identity row moves its contents up 8 px to separate the signature/Menu hit areas from the view links crossing the rule. The overlay header repeats this inset so the signature stays in the same position when Menu opens. This keeps the bar at 80 px; spacing must be checked using link bounds, not text appearance alone. The mobile signature and Menu controls use `relative focus-visible:z-10` so their keyboard outlines draw above the adjacent switcher surround.

In the local November 24 refinement, from `lg` the shared map/gallery toolbar sticks at viewport top after the global header leaves; the map sticks 56 px below it. Owner correction, 2026-11-25: retain the previous desktop canvas height, `100dvh - 176px`, instead of expanding it when making the header scroll. This restores overview framing with the existing camera rules. Once pinned, the map ends 120 px above the viewport bottom. Scrolling does not resize WebGL. The former header measurement and observer remain removed. Below `lg`, the map and separate location-chip/summary rows remain nonsticky. Mosaic's own toolbar sticks at viewport top at every width. Gallery-result resets account for the 56 px desktop toolbar and no global-header offset.

## Footer

The footer uses a Neutral 900 band, white signature asset, Neutral 200 navigation links, Neutral 400 copyright, and an RSS link. Stream-page pagination should meet the footer directly without an intervening pale band; see [Stream Pages](../patterns/stream-pages.md#pagination).

Production update, 2026-11-26, runtime `87b6ac9`: the shared RSS link includes the Lucide RSS icon and defaults to **Follow along via RSS**, with the underline confined to the label. `siteRssLabel` controls authored wording, and `/feed.rss` remains the destination. The homepage does not duplicate the link below Recently added. Production Site Settings was preserved, so its existing **RSS feed** wording remains until edited by the owner.

Released responsive refinement, 2026-11-24: below 768 px the signature, stacked links and copyright/RSS share a left edge with 24 px side gutters. From 768–1023 px, links form two columns below the centered signature; from 1024 px, the current six destinations form one centered row. The link list retains its authored order. Outer vertical padding is 40 px on mobile and 48 px from tablet, with 24 px between signature, navigation and copyright. Mobile links and RSS retain 44 px targets and visible focus. The signature home link also has a visible focus outline. Copyright and RSS wrap when needed.

Source: runtime `a6d7953` (`_components/global-footer.twig` and generated Tailwind CSS) and frontend `b63b88b` (`scripts/qa-control-targets-browser.mjs`). Local Chromium checks passed footer alignment, responsive rows, nonoverlapping targets and native navigation at 320/390/768/1280 px; screenshots were inspected at 390/768/1280 px. Both are included in production release `20261125013319` (runtime `aa1a657`, frontend `b0ade25`). Final live checks passed at 320/390/768/1280 px: six mobile rows, three tablet rows in two columns, and one desktop row. The September removal of Mastodon remains in effect; RSS is retained.

## Implementation Rule

Implement new behavior with Alpine.js and new styling with inline Tailwind utilities. Ask the site owner before introducing an exception. See [Contributing](../contributing.md#frontend-implementation-rule) for the durable rule accepted on 2026-09-28.

## Review Evidence

Production verification, 2026-09-28: website `48f6249f626c0ef78d32a6cdbf0a4a339df6661e` and frontend `6f981f56bdac73fe90b39dceed832bb5a4fadf62` are deployed, including the final adjacent-dot alignment and Menu/Close sizing. All six changed runtime paths matched the committed source by SHA-256, and the publicly served CSS and JavaScript matched as well. All 27 production navigation checks passed with zero runtime errors; the deployed 390 px Places menu was also visually reviewed. Local browser results below retain their separate scope, and this navigation result does not establish a passing full-site browser audit.

Personal Index source review, 2026-09-28: uncommitted website changes above `fcfbf500678f6c156155234846eac75e3c1bb232` update `global-header.twig`, `global-header-nav-mobile.twig`, and the desktop home focus reference in `global-header-nav-primary.twig`. The approved overlay uses Alpine behavior and inline Tailwind styling. All 27 updated local Chromium navigation checks passed with zero runtime errors: responsive header fit, stationary underlying content, trapped focus and return, background scroll lock, breakpoint reset, actual destination/current states, preserved Places geometry, and no-JavaScript reachability. Tested widths include 320, 390, 767, 768, 1024, 1280, and 1440 px, with 667 × 375 px short-screen coverage. Visual review covered the 390 px menu, active Places/About states, and short landscape state. These checks do not establish Safari, physical-device, or screen-reader coverage; no deployment is claimed.

The required seven-route release run passed content, asset environment, frontend build, and font QA, loading all 48 faces on each route. Browser QA passed `/about`, `/contact`, `/photography`, `/photography?view=mosaic`, `/photography?view=posts`, and `/kyoto-in-fall`, but the overall run failed on `/` because an external Google ad-traffic-quality request returned `net::ERR_NAME_NOT_RESOLVED`. No overall release-QA pass is claimed. Earlier results below describe the preceding disclosure and do not verify the overlay.

Initial disclosure source reviewed on 2026-09-28 in uncommitted `bentilden.com` changes above `b1cf61ef358dc56cce21402f973740ca5d6ad174` and frontend changes above `f3f709f178c9df6a67c823353d381aa994b09a2b`: the files listed in this page’s metadata, including the shared header, both responsive variants, layout, and Places measurements. The new behavior uses Alpine directives and the new styling uses inline Tailwind utilities. Local Chromium verification on 2026-09-28 passed 18 navigation checks: 16 interactive/layout checks plus two no-JavaScript checks, with no page runtime errors. Coverage includes widths 320, 390, 767, 768, 1024, and 1440 px, short 667 × 375 px reachability, focus/Escape and outside dismissal, page scrolling, breakpoint reset, and current destinations. All six fallback links remain reachable at 390 × 844 and 667 × 375; the short-screen case retains 24 px of page context.

All 22 Places browser checks passed after the header change, including a stable 96 px header with zero map-canvas mutations across 185 sampled frames. Scoped release QA passed content, asset-environment, build, fonts, and browser checks on `/about`, `/contact`, `/kyoto-in-fall`, `/kyoto-guard-tower`, `/photography`, and `/photography?view=posts`; all 48 declared font faces loaded on each route. The browser font check now requires Micro typography only when the page contains a Micro target.

The passing release scope excludes the homepage: an earlier full run encountered an external Google DNS failure there. A Places fixture initially sent Escape before Alpine's delayed focus trap was ready; the passing rerun waits for focus and asserts closure, with no accompanying product change. The result JSON and release log were inspected for this summary; their sanitized combined receipt is retained in private project notes. These checks do not establish Safari, physical-device, or screen-reader behavior. No navigation deployment is claimed.

Scoped divider refinement, 2026-09-28: the stronger outer rule, desktop group spacing, single mobile boundary, and softer Places switcher line were inspected in uncommitted `global-header-nav-primary.twig`, `global-header-nav-mobile.twig`, and `_places/index.twig` above website `b1cf61e`. The mobile identity row uses `h-[calc(5rem-1px)]` to retain the 80 px closed-header total after moving the 1 px border to the outer header. Existing Alpine behavior is unchanged. All 18 local navigation checks passed for the refinement with no runtime errors. Computed styles confirmed the 1 px outer rule at 70% opacity, 40/56 px group gaps, absent desktop separator, no row/menu boundary, and no horizontal overflow at 1440, 768, and 390 px. The header retained its 96 px desktop and 80 px closed-mobile height; the scrolled desktop map remained at 112 px. Screenshot inspection was reported for the desktop and mobile states.

The refinement’s scoped release QA passed on `/about`, `/contact`, `/kyoto-in-fall`, `/photography`, and `/photography?view=posts`, including all 48 font faces on each route. This is a separate result from the preceding release run. The full Places browser suite was not rerun for this styling-only change, and the homepage was outside its release scope. Result JSON, measurements, and the release log were inspected and summarized in the retained private receipt. No deployment is claimed.

## Related Pages

- [Accessibility](../accessibility/index.md) covers modal state, focus, and the review bar.
- [Layout](../foundations/layout.md) covers header/content boundaries.
- [Areas of Interest](../patterns/areas-of-interest.md) explains the category identities behind the authored navigation labels.
- [Render Audit](../audit/render-audit.md) preserves historical findings from the previous navigation.


Scoped Posts spacing check, 2026-11-30: Places/Work/Food have equal spacing from their segmented control to the first visible post content at each tested breakpoint. Places' toolbar clearance lives inside the Map/Mosaic views, not their shared root, so direct Posts loads and reactive view changes agree. Before/after checks confirm unchanged map/mosaic toolbar and canvas geometry. Source: `_places/{index,mosaic}.twig`, `category.twig`; uncommitted local dev only.


Scoped in-place switching review, local 2026-11-30: actual Work/Food retain filter and carousel state across view changes, cancel superseded fetches, and announce loading/failure. A failed load keeps the current view and offers a native page link. Only one view is visible and exposed to assistive technology. Hidden Work mosaics hold their position. Source: uncommitted runtime `category.twig`, `_layout.twig` and frontend `section-browser.js`, `food-carousel.js`, `work-filter.js`, `work-mosaic-showing.js`, above runtime `2f93125`/frontend `9f888f7`. Local Chromium checks cover keyboard/history, caching, direct paginated Posts, fetched-view initialization, viewer reuse, failure/retry and native fallback. No production claim.

Places location-pill width, local 2026-11-30: at the 1024px two-column explorer breakpoint, the location toolbar spans both map and photograph columns. Pills keep their content-based widths, horizontal overflow and drag behavior. The 56px toolbar row, map/photo geometry, responsive selector clearance and sticky positions remain. Source: uncommitted `_places/index.twig`; local responsive geometry checks, not deployed.


Posts spacing refinement, local 2026-11-30: add 10px above the chronological stream at desktop widths (768px+), equally in Places, Work and Food. Mobile spacing is unchanged. This supersedes the earlier desktop Posts gap measurement while retaining its cross-section consistency. Source: uncommitted `_components/section-posts.twig` and `_places/index.twig`, using `md:pt-[10px] md:bg-white`; the added space matches the white start of the first article. Background correction verified after reactive switches at mobile/desktop widths locally.


### Section Controls And Raised Artwork Layers

Local correction, 2026-12-01: keep the section view control above expanded Work mosaic artwork, with the ordinary global header and page content below that artwork. Section view navigation uses `z-50`; the raised mosaic preview uses `z-30`. The shared header wrapper is positioned without a z-index, so it cannot trap the segmented control and header in one stacking context. This applies to Work/Food navigation and the enhanced/native Places control. Layering is independent of the mosaic’s geometry, scale and transition timing. Full-screen navigation and image-viewer dialogs retain their existing higher layers.

Sources: runtime `templates/_components/global-header.twig`, `templates/_components/section-view-navigation.twig`, `templates/_places/view-navigation.twig`; frontend `scripts/qa-work-mosaic-hover-browser.mjs`. Local hit-testing verifies top-row artwork over the header and controls over intersecting artwork at 800/1440px for both project/logo collections. The 57 mosaic, 37 section-browser and 16 focused header/Places/mobile-navigation cases pass. Chromium/emulated viewports only; local, not deployed.

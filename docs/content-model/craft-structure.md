---
title: Craft Structure
type: content_model
status: observed
source_of_truth: observed production code
audience:
  - development
  - content
source:
  - bentilden.com/config/project/sections
  - bentilden.com/config/project/entryTypes
  - bentilden.com/config/project/fields
  - bentilden.com/config/project/imageTransforms
  - bentilden.com/config/project/volumes
  - bentilden.com/docs/craft-authoring-standards.md
  - bentilden.com/templates/_entry-content/cheatSheet/print.twig
owner: Documentation owner
created: 2026-06-06
last_reviewed: 2026-06-06
review_status: needs audit
---

# Craft Structure

Production confirmation, 2026-12-01: runtime `f4f3683` and frontend `88dda62` deploy the CKEditor Content/Commentary foundation and editor-control follow-up to staging and production. The toolbar groups writing, lists/structure, Image/Video/content insertion, formatting, and code/search/source/fullscreen; fullscreen is last. Drop cap paragraph follows Paragraph, Image has one insertion route, and Video supports uploads or YouTube/Vimeo in full Content contexts. Call to Action and clearer media handles retain native identities. Cheat Sheet Background uses Content (including existing photos); Preview Image remains separate metadata. Both environments passed native migration/source checks and phone/desktop/no-JavaScript browser checks with their own content preserved. This supersedes earlier development-only qualifications for these changes; dated observations keep their original scope. Source: native Project Config, `modules/content/CompositionRelease.php`, shared content/Video templates and frontend Work content flow.

Craft structure is a design-system input. Entry type controls content shape, Areas of Interest control broad subject identity, and Matrix blocks control article composition.

## Sections

| Handle | Type | URI | Template |
| --- | --- | --- | --- |
| `homepage` | Single | `__home__` | `index` |
| `about` | Single | `about` | `_entry.twig` |
| `posts` | Channel | `{slug}` | `_entry.twig` |
| `areasOfInterest` | Structure, one level | `{slug}` | `category` |
| `siteSettings` | Single | No public URL | None |

## Taxonomy And Navigation

| Handle | Type | Role |
| --- | --- | --- |
| `areasOfInterest` | Structure entries | Drives topic pages, article icons, broad navigation, and `bt-article-topic-*` classes. |
| `globalHeader` | Navigation | Primary header and mobile navigation. |
| `globalFooter` | Navigation | Footer links. |

Use Areas of Interest for broad lanes such as Blog, Cooking, Design, and Places (the `photography` identity). Use tags for narrower cross-cutting subjects.

## Entry Types

| Entry type | Role |
| --- | --- |
| `story` | Prose-led article composed from Matrix blocks. |
| `gallery` | Image-led entry that can render dense gallery layouts. |
| `featuredImage` | Single-image entry with text alongside media. |
| `recipe` | Cooking entry with shared introduction and locally implemented Overview/Ingredients/Steps/Notes/Nutrition sections. |
| `cheatSheet` | Reference-first post with ordered, titled reference sections and optional background, image, sources and review date (deployed November 25). |
| `referenceSection` | Nested Cheat Sheet section with a native heading and the existing rich-text `text` field. |
| `about` | Static about page content. |
| `areaOfInterest` | Topic identity, label, URL, and optional Lucide icon. |
| `siteSettings` | Shared site description, avatar, signatures, and footer wording. |
| `homepage` | Curated homepage statement, introduction, and ordered sections. |
| `homePhotography`, `homeWork`, `homeCooking`, `homeRecent` | Nested homepage sections, at most one of each kind. |
| `workProject` | Work case-study type, with ordered text, artwork, comparison and motion blocks; see the [Work presentation contract](../patterns/areas-of-interest.md#work-portfolio-presentation). |
| `homeFeature` | Selected post and overrides scoped to a homepage placement. |
| `text`, `button`, `html`, `heading`, `callout` | Nested Matrix block entries. |
| `ingredient`, `step`, `stepIngredient` | Native recipe rows, steps and linked per-step ingredient usages (local addition, October 20). |

## Matrix Fields

| Field | Entry types | Notes |
| --- | --- | --- |
| `workBody` | Text, Work artwork, Work comparison, Work motion | Work project only; Project content, with Add content. |
| `story` | Text, Button, HTML | Main article composition field; configured authoring options are narrower than the available legacy templates. |
| `gallery` | Gallery | One gallery block for gallery entry type layouts. |
| `featuredImage` | Featured Image | One featured-image block for featured-image entry type layouts. |
| `ingredients` | Ingredient | Recipe ingredient rows. |
| `steps` | Step | Recipe instruction rows with optional heading, ingredient references and inline Captioned images; legacy process image retained. |
| `cheatSheetSections` | Reference section | Versioned, ordered reference groups; native rich text supports tables, lists and links. |
| `homeSections` | Homepage section types | Ordered, independently enabled sections on the Homepage single. |
| `homeFeatures` | Homepage feature | Ordered post placements inside Photography, Work, and Cooking sections. |

Scoped authoring cleanup, 2026-12-01, runtime `8d893f8`, verified natively in development/staging/production and in 390/1440 px Chromium: Story, Gallery and Featured Image retain their ordinary content fields and omit Work presentation/organization controls. Work project owns the ordered `workBody`; project selectors require that native type. The shared `text` field displays **Rich text** without changing its handle or editor settings. Work's field displays **Work project content**, with **Project content** in its layout and **Add content** in its insertion menu. See the [Work authoring boundary](../patterns/areas-of-interest.md#work-portfolio-presentation).

## Homepage Composition

The Homepage single keeps its root URI and `index` template. Its Introduction tab contains `homeStatement` and `homeIntroduction`; Sections contains `homeComposition` and `homeSections`. The composition choice pairs adjacent Photography and Work sections on desktop or keeps them stacked. Section order is also the mobile reading order. Duplicate section kinds must be removed before publishing; disabling one does not make the duplicate valid.

Each curated placement selects an existing published post through `homePost`. Optional copy, image, crop, alt text, and destination overrides affect this placement only. Photography and Cooking expose layout presets; Work preserves complete artwork. Recently Added derives a chronological list with count, area, date, and featured-post controls. See [Homepage](../patterns/homepage.md) for layout rules and renderer sources.

Production layout-control extension, 2026-11-26, runtime `87b6ac9`: the existing `homePhotoLayout` dropdown adds `strip`, and `homeCookingLayout` adds `editorial`. No new field handles or entry types are introduced. Editorial groups selected Cheat Sheet posts separately from the first non-reference lead and later supporting posts, using native `homeFeatures`/`homePost` relations and the same public/stream eligibility rules. See the [homepage contract](../patterns/homepage.md#homepage-evolution). These configuration options are deployed; saved production layout choices remain owner-controlled.

Scoped source review, 2026-09-29: the Homepage and nested-type rows above were checked against deployed `bentilden.com` release `5871297`, including `modules/homepage/Schema.php`, `Validation.php`, `ViewModel.php`, and the corresponding project configuration. The public homepage renders this model; see [Homepage verification](../patterns/homepage.md#implementation-and-verification). Other content-model tables retain their earlier review scope.

Rendering update, 2026-10-17: the homepage refactor in runtime `ad8ae26`, verified in deployed `816d084`, removes the historical `ViewModel.php` layer while retaining the native content model. Twig uses the actual field handles; PHP retains validation, CP controls, and narrow shared rules. See [Where To Edit](../patterns/homepage.md#where-to-edit) and the [field traceability rule](../contributing.md#craft-field-traceability). This preserves the existing native field handles and schema.

## Layout And Classification Fields

| Field | Type | Notes |
| --- | --- | --- |
| `alignment` | Position field | Enables `center`, `left`, and `right`; inactive options include `drop-left`, `drop-right`, and `full`. |
| `areaOfInterest` | Entries | Maps posts to broad subject lane and icon treatment. |
| `hideFromStream` | Lightswitch | Excludes posts from stream pages. |
| `previewImage` | Assets | Optional listing/share override before template fallback logic runs. |

## Asset Fields

| Field | Type | Notes |
| --- | --- | --- |
| `mainImage` | Asset, max 1 | Primary recipe image. |
| `image` | Asset, max 1 | Featured image block image. |
| `images` | Assets | Gallery block images. |
| `image2` | Asset, max 1 | Optional recipe step image in current project config. |
| `caption` | Plain text | Visible image caption metadata. |
| `imageDetails` | Plain text | Image details and credit; local handle update, 2026-12-01. |
| `optimizedImages` | ImageOptimize | Responsive editorial image source set. |
| `optimizedThumbnails` | ImageOptimize | Responsive thumbnail source set. |

## Location Fields

Released revision, 2026-10-20 (runtime `e00d55e`): `locations` is a Structure with native titles and `locationPosition` (Maps). `photoPlace` is a single Entries relation on gallery blocks and photo assets; the gallery labels it Default location. Asset `photoLocationSource` now exposes Automatic / Use location’s map position / Set custom position. `photoLocation` appears only for custom mode. `placeName` and `galleryLocation` remain hidden migration storage, not editing controls. Location selectors show ancestry to distinguish repeated names. See [hierarchy behavior](../patterns/places.md#local-hierarchical-locations-revision). The table below describes the preceding production model.

| Field | Type | Placement |
| --- | --- | --- |
| `galleryLocation` | Maps | Gallery block; inherited when the photo uses Gallery location or Automatic without GPS. |
| `photoLocationSource` | Dropdown | Photos asset Location tab; Automatic, Embedded GPS, Gallery location, or Custom location. |
| `photoLocation` | Maps | Photos asset Location tab; shown and used for Custom location, applying to every use of that asset. |
| `placeName` | Plain text | Gallery and Photos layouts; public label independent of coordinates, hidden on the asset when Gallery location is selected. |

The Photos Location tab also displays read-only embedded-GPS status. This status comes from the GPS index; it is not an editable location field.

See [Photo Locations](assets-media.md#photo-locations) and [Places](../patterns/places.md) for precedence, shared assets, and public eligibility.

Scoped source review, 2026-09-28: the location fields/layouts, category label, and Story block list were checked against the first-release `bentilden.com` source at `b1cf61ef358dc56cce21402f973740ca5d6ad174`. Story permits Text, Button, and HTML; older templates alone do not establish authoring availability. Other tables retain their prior review scope.

## Image Transforms

| Handle | Width | Height | Mode |
| --- | ---: | ---: | --- |
| `largeImage` | 1800 | auto | fit |
| `featuredImage` | 1200 | auto | crop |
| `galleryThumbnails` | 500 | 500 | crop |
| `inStoryLarge` | 700 | auto | fit |
| `inStorySmall` | 300 | auto | fit |
| `avatar` | 250 | 250 | crop |

## Authoring Standards

Production follow-up, 2026-11-25: runtime `9eb44a1` deploys the accepted model and compact print to staging and production. Twelve existing monthly seasonal articles now use Cheat Sheet with native identities, original URLs/dates, metadata, photos and hidden-from-stream flags retained. The year-round overview remains Featured Image; Air-frying remains an unpublished local draft. Complete RSS supports ordered references without adding hidden monthly posts to the public feed. Both environments passed native configuration/content checks and all-twelve responsive/no-JavaScript/print checks. Earlier local-only statements below are historical checkpoints.

Development follow-up, 2026-12-01, runtime `84c775d`. The **Background** tab uses a single Content editor for text and Captioned image embeds. **Metadata → Preview Image** remains the explicit image for the Food listing and social sharing. Existing Background photos were migrated into the Content editor in local development.

Scoped v1 acceptance, 2026-11-25: local runtime work based on `5a4ad3f`
adds Cheat Sheet within Posts through `modules/cheatsheets/Schema.php` and generated
Project Config. Title, summary, subject, tags and preview image reuse existing
fields. Optional `introduction` precedes `cheatSheetSections`; `story` and
`featuredImage` provide background. `cheatSheetSources` and `cheatSheetReviewed`
are optional, and the review date is explicitly authored. Reference sections
use native titles and the existing table-capable `text` field. Twig reads native
fields and preserves unsaved section content/order and disabled states. Food is
the first use; subject selection remains unrestricted. Cheat Sheet dispatch also
retains the reference format when assigned to Work. See runtime
`docs/craft-authoring-standards.md` for authoring details. The owner accepted this as v1 locally;
this is not a claim of deployment. The reference frame uses the recipe nutrition
label’s Neutral 200 outline, Neutral 50 surface and Neutral 300 rules, with
charcoal headings. The frame has 16 px rounded corners, a 6 px mobile / 9 px
desktop border and 12 px mobile / 48 px desktop padding. At 768 px the
section jump links change from a stack to a wrapping running line. Print hides
these controls and removes the frame. V1 source: runtime `c638a5b`;
frontend browser QA: `220b637`. These are local checkpoint commits, not a release.

- Entry type defines shape.
- Area of Interest defines broad subject identity.
- Tags define specific subjects, places, tools, people, events, or series.
- Matrix and nested entries should have useful title formats and card previews.
- Raw HTML blocks should be rare and clearly labeled.
- Images should be uploaded into entry-owned folders and carry native alt text when public.

## Audit Notes

- The content model is tightly coupled to template naming conventions.
- Development naming follow-up, 2026-12-01, runtime `9f892a8` / frontend `a50a198`: `gallery2` → `imageGallery`, `featuredImage2` → `featuredImageMedia`, Button → Call to Action (`callToAction`), Work motion → Video (`video`). Native identities are retained; root Gallery/Featured Image Post types stay distinct. Dated production observations retain their prior handles.
- Asset metadata fields are important design-system inputs because captions, details, alt behavior, and responsive image output depend on them.

## Related Pages

- [Matrix Blocks](../components/matrix-blocks.md) connects entry types with template resolution.
- [Areas of Interest](../patterns/areas-of-interest.md) explains the taxonomy contract.
- [Assets & Media](assets-media.md) expands on image metadata, ownership, and delivery.
- [Content QA](../operations/content-qa.md) describes repeatable checks for content-model drift.

## Identity Icon Field

Local approved implementation, 2026-10-18: optional `identityIcon` is a Verbb Icon Picker field on the Areas of Interest entry layout and Homepage entry type, in an Identity tab. It is restricted to the complete local Lucide SVG set. Each topic/page stores its own selection. Navigation reads its linked destination's selection; posts read their native `areaOfInterest` topic entry. About and Contact layouts are unchanged. Schema and set definitions travel through Project Config; icon selections and navigation-node links are content values. See [Areas of Interest](../patterns/areas-of-interest.md) and [Icons](../components/icons.md). Sources: local uncommitted `modules/identityicons/Schema.php`, `Seed.php`, and corresponding Project Config above runtime `0221ddc`.


## Entrification

Scoped local review, 2026-10-18: uncommitted runtime changes above `9df63e7` convert the four existing Areas of Interest categories into Structure entries and Site Settings into a URL-less Single, using Craft 5.11.5.1 native entrify commands through a content migration. This supersedes the category/global model in earlier dated evidence. The Single hides title/status controls; `preloadSingles` keeps direct `siteSettings` Twig access. Both topic relation fields are Entries fields, retaining their handles and field identities.

Editors use **Entries → Areas of Interest** and **Entries → Site Settings**. Topic icon ownership and rendering stay the same. Navigation nodes link to the topic entries; existing topic IDs, UIDs, URLs, fields, post relations, and saved homepage links are preserved. No styling changes accompany this conversion. Craft's [entrify commands](https://craftcms.com/docs/5.x/reference/cli.html#entrify) perform the native element conversion; `modules/content/Entrification.php` preserves plugin references and typed content links. Deployment requires the matching content migration as well as Project Config. These observations establish local behavior, not deployment.

Commit update, 2026-10-18: runtime `325a94f` contains the entrification implementation described above. The earlier uncommitted wording records the verification point. Staging deployment is separately authorized; production promotion is not.


### Recipe model update, October 20

Uncommitted local Project Config and `modules/recipes/` above runtime `73e495d` add `stepHeading`, `stepIngredients`, `recipeIngredient` and `stepIngredientQuantity`. The existing optional `story` field is labeled Overview only in the Recipe layout. Step's existing contextual `text` (`text2` globally) gains native CKEditor Captioned image entries; `image` (`image2` globally) remains a legacy fallback. [Recipe Content](../components/recipe-content.md#step-anatomy-and-authoring) documents ownership constraints, quantities, authoring order and rendering. The existing Recipe requirements remain. This is a dev implementation; no production application is claimed.

Local handle update, 2026-12-01: the same Instructions field is now `stepInstructions` globally and in the Step layout, retaining its identity, content and editor settings. The source change in runtime `13f3a40` is local only. See [Step Anatomy And Authoring](../components/recipe-content.md#step-anatomy-and-authoring) for the current local field contract.

Quantity production update, 2026-10-20, runtime `f47d90c` (implementation `38782f8`): `quantity` and `stepIngredientQuantity` are native single-line Plain Text fields accepting integers, decimals, fractions and mixed numbers with shared server validation and exact arithmetic. Field/layout identities and optional step inheritance remain. See [Quantity Formatting](../components/recipe-content.md#quantity-formatting) for the accepted contract and limits. Production native field settings and no pending Project Config were verified after activation; existing content is unchanged.

Single ingredient catalog, deployed 2026-11-29 in runtime `2b2a3a8`. Recipe ingredient and Step ingredient rows use the native `sharedIngredient` Entries field to select a name from the URL-less Ingredients section. Each row has its own quantity, unit, and `ingredientPreparation`. See [Recipe Content](../components/recipe-content.md#step-anatomy-and-authoring) for authoring and presentation.

## Cheat Sheet Print Refinement

Scoped local follow-up, 2026-11-25, above runtime `5845bff`: print now uses a
separate composition matching `recipe/print.twig`’s Arial typography, 8.5 pt
uppercase format label, 24 pt title and 13 pt section headings with fine dark
rules. Reference text uses 10.5 pt type in two columns; notes use 9.5 pt. The
layout keeps native tables/lists, introduction, sources and an explicitly
authored review date. Text background follows when present. Navigation,
posting date, screen frame and imagery are omitted. The ordinary screen
presentation is unchanged.

Both local drafts fit one Letter or A4 page at 100% with half-inch margins,
with all eighteen timing rows and thirty-six produce groups retained. Longer
references may flow to more pages at the same sizes; no forced shrinking or
one-page cap is applied. The updated browser QA checks actual PDF pagination
for the two examples and print without JavaScript. All four final proof pages
were rendered and visually reviewed. The owner accepted this refinement locally
on 2026-11-25; this is not a deployment or a physical-printer audit.

Print checkpoint source: runtime `b15939a`; browser/pagination QA `ef1a59f`.
These original commits were integrated into production release `9eb44a1`. Live-page QA is published through frontend `213bc8f`. January, October and November each fit one Letter/A4 page in staging and production at 100% with half-inch margins; all twelve retain their groups in print markup. This is Chromium PDF evidence, not a physical-printer or all-month pagination audit. Local Air-frying proofs remain separate and do not imply publication.


Local field naming update, 2026-12-01, uncommitted above runtime `13f3a40`: `catalogIngredient` / `ingredientOriginalText` distinguish the catalog relation from original wording; `homeRecentAreas` names the actual topic selection. Recipe timings use `recipePrepMinutes`, `recipeActiveMinutes`, `recipeTotalMinutes` and descriptive `recipePrepTimeText`, `recipeCookTimeText`, `recipeTotalTimeText`. Button text is `buttonLabel`; asset details use `imageDetails`; map controls use `photoMapPosition` and `photoMapPositionMode`; artwork backgrounds use `workBackgroundColor`. Field/layout identities and stored content remain. Dated production examples above retain their original handles. No production application is claimed. Source: matching Project Config field files and native PHP/Twig consumers.

Production field-name update, 2026-12-01, runtime `7617e91`: fifteen fields retain their identities and content while adopting clearer names and handles. Recipe rows use `catalogIngredient` / `ingredientOriginalText`; Step uses `stepInstructions`. Times use `recipePrepMinutes`, `recipeActiveMinutes`, `recipeTotalMinutes` and descriptive `recipePrepTimeText`, `recipeCookTimeText`, `recipeTotalTimeText`. Recently added selects `homeRecentAreas`; Button text is `buttonLabel`; asset details use `imageDetails`; map controls use `photoMapPosition` / `photoMapPositionMode`; artwork backgrounds use `workBackgroundColor`. Native staging/production config, retained IDs/layouts and exact protected-content fingerprints were verified. Dated older examples retain their previous handles. Sources: matching Project Config files and PHP/Twig consumers. This production confirmation supersedes the December 1 local-only field-naming observations above.

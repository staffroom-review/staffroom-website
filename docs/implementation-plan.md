# Implementation Plan

## Current checkpoint — October 27, 2026

### Verified repository and production baseline

- GitHub repository: `staffroom-review/staffroom-website`; production branch: `main`.
- Connected Vercel project: `staffroom-website`; production domain: `www.staffroomreview.com`.
- The last verified production deployment before Section 4 work was marked `READY` at commit `4c27b0223b8c18af09f0239029f9a91d0630fc3f`.
- Vercel Authentication is enabled for **All Deployments**; the editor confirmed that a signed-out Incognito visit requests Vercel login.
- GA4 activation remains deferred and does not block public content work.

### Section 3 — explicit deferred review, not approval

Homepage Section 3, **“Recommended for teachers,”** is deployed and technically checked, but **not visually/editorially verified or approved** by the editor. On October 27, the editor explicitly instructed that review and approval be deferred until several further builds are complete, and authorised Section 4 to proceed in the meantime. This is a recorded one-off override of the usual stop gate for this sequence; it must not be described as Section 3 approval.

### Section 4 — implementation and technical route verification complete; editorial review deferred

Homepage Section 4, **“The School Behind the School,”** is implemented, committed and technically checked on the production domain. Section 4 code commit `1c28d4b9e31a91e049d33571c45239fe22a06ebd` is deployed and marked **READY**. Live checks returned successful HTTP 200 responses and matching article titles for the homepage and all five canonical story routes:
1. “The invisible architecture of a good school” — `/stories/the-invisible-architecture-of-a-good-school`; Story ID `SR-2026-0076`; complete 1,200+ word essay with its PARAKH NCERT source note.
2. “The administrator who remembers every child's name” — `/stories/the-administrator-who-remembers-every-childs-name`; Story ID `SR-2026-0077`; complete 1,500+ word profile based on published reporting about Christ Church School, Byculla.
3. “When Marks Become the Only Language Parents Understand” — reuses canonical Story ID `SR-2026-0075`.
4. “A parent meeting is never only a parent meeting” — preserves Story ID `SR-2026-0012`; completed article body and canonical route.
5. “The timetable is a map of priorities” — reuses canonical Story ID `SR-2026-0005` and its established title alias.

The canonical bodies are in `data/story-articles.js`; all five cards have canonical-route and story-analytics wiring in `app/page.js`. The approved section composition, selected artwork and responsive layout were otherwise left unchanged. The human-readable index in `docs/story-mastercopy.md`, canonical registry and source provenance were updated. New angles were compared with related and held stories. Each new article uses a distinct cited source set; no source from the existing article store was reused for these new bodies.

**Editorial status:** Section 3 (“Recommended for teachers”) and Section 4 remain **UNVERIFIED / NOT APPROVED** by the editor. The editor expressly deferred the combined visual/editorial review until after several more builds. Technical route checks and a Ready deployment are not editorial approval. Continue under this explicit deferral.

### Homepage sequence and current deferred-review instruction

1. Section 3, “Recommended for teachers,” remains unverified and unapproved.
2. Section 4 has passed production response/title checks for all five canonical story routes; its editorial approval remains deferred.
3. **Next build: Section 6 — the five-column collection.** Section 5 remains reserved unless the screenshot-led homepage specification expressly authorises it.
4. The editor has instructed that several additional builds should be completed before the combined visual/editorial review of Sections 3 and 4. Continue one section per build, keeping verification status explicit.
5. Preserve approved desktop/tablet/mobile design, protected content and existing functionality; no unrelated redesign or analytics work.
6. After the editor’s deferred review, implement requested revisions before treating the relevant sections as approved. Complete final production/accessibility, imagery, metadata, internal-link and fidelity QA after the homepage is finished.

### Legacy homepage visual sequence (completed work record)

1. Final visual review of global typography.
2. Verify/fine-tune Section 1.
3. Verify/fine-tune Section 2.
4. Verify/fine-tune Section 3.
5. Verify/fine-tune Section 4.
6. Keep Section 5 reserved.
7. Verify/fine-tune Section 6.
8. Verify/fine-tune Section 7.
9. Reconstruct/refine mobile from mobile evidence.
10. Refine tablet using the shared responsive system.
11. Replace structural placeholders with final free/licensed imagery.
12. Production/accessibility QA.
13. Final side-by-side fidelity pass.

## Analytics roadmap relationship

Analytics is a parallel product track, not a gate on public webpage completion.

- The server-side reporting adapter is implemented and safely returns explicit unavailable/insufficient-data states when GA4 is not configured.
- Live GA4 activation is deferred until the editor is ready to complete the external provider setup.
- The rule-based Editorial Intelligence layer may be built and tested independently using normalized test/fixture data and later connected to measured GA4 data.
- Do not block a page, section, article route or responsive implementation because GA4 credentials are missing.
- Do not present test/derived values as live measurements.
- When GA4 is later activated, verify production receipt and then enable live-data-driven editorial signals without redesigning the public site.

## Navbar sequence

1. Stories — Family 1: Editorial publication.
2. Teachers — Family 2: Topic-led editorial hub.
3. Classrooms — Family 2: Topic-led editorial hub, adapted to classroom content.
4. Schools — Family 2: Topic-led editorial hub, adapted to school-life content.
5. Ideas — Family 3: Ideas/perspective/long-form.
6. World — Family 3: Ideas/perspective/long-form, adapted to comparative/global material.
7. Voices — Family 3: Ideas/perspective/long-form, adapted to first-person/human stories.
8. More — collapsible menu containing Podcasts, Learning, Visual Essays and Blog. Newsletter and Events remain direct top-level links.
9. Site-wide navigation verification.

Each navbar page requires implementation, responsive verification, visual review and explicit approval before the next page begins.

### Typography verification

The Lora review implementation has been verified against the live production output. The rendered document now uses Lora as the main homepage editorial typeface, with Archivo explicitly retained for the header/navigation and footer utility layer. The updated build also generated a new immutable CSS asset, eliminating the previous possibility of a browser retaining an older cached typography stylesheet.

## Final imagery checkpoint

The structural placeholder-art pass is now replaced with distinct free-use Unsplash imagery across every homepage image placement. Image sources are isolated in `data/imagery.js`, while the existing `Feature`, `Story` and `CollectionColumn` primitives remain responsible for rendering the images; this preserves the approved desktop/mobile/tablet architecture and avoids duplicated image markup.

All image placements retain the documented rectangular crop ratios and the existing responsive DOM/order. The reused placeholder key for the Subjects collection has been split into its own image source so no homepage placement repeats an image.

The selected sources are official Unsplash photo pages identified as free to use under the Unsplash License. Source URLs are retained in the imagery data for auditability. Because Unsplash notes that separate rights can apply to recognizable people, trademarks, logos and depicted works, this pass does not treat the platform license as a blanket clearance of every third-party right.

**Approval gate:** final imagery is implemented and deployed. Stop here for visual review; the next approved work is production/accessibility QA followed by the final side-by-side fidelity pass.

### Imagery source correction

The first production imagery deployment used Unsplash `/photos/<id>/download` endpoints. Those redirect/download endpoints did not render reliably in the deployed page, so the imagery layer has been corrected to use the corresponding `images.unsplash.com` CDN resources directly. Existing component structure, crop ratios, responsive order and story content remain unchanged; source-page URLs remain recorded for auditability.

## Production/accessibility QA checkpoint

The final imagery deployment has passed the production error scan with no runtime errors in the selected 24-hour window. The accessibility QA pass also corrected the homepage heading hierarchy by providing one page-level H1 and using H2 for reusable feature headings, tightened SectionHeader labelling so `aria-labelledby` targets the actual section heading, added a keyboard-accessible skip link to the main content, and marked only the above-the-fold hero image as eager/high priority while retaining lazy loading for secondary imagery.

No homepage copy, visual architecture, responsive breakpoints or component layout rules were changed by this QA pass. The build is ready for the final side-by-side fidelity review.

**Approval gate:** production/accessibility QA is complete. Stop here for visual approval of the final imagery + QA state; the next step is the final side-by-side fidelity pass.

## Final fidelity implementation checkpoint

A final code-level fidelity audit against the active screenshot-led geometry was completed after the accessibility heading change. The reusable feature component now has matching H2 selectors for the desktop, central-feature, feature-chapter and mobile typography rules; the opening feature also uses the approved vermillion token instead of the stale colour reference. These corrections restore the intended feature sizing/colour behaviour without changing the documented section geometry, content, imagery, component structure or responsive breakpoints.

The active reference evidence confirms the approved 1440px calibration, approximately 1320px content field, documented 3/6/3 and 8/4 compositions, dense three-column recommendation section, five-column collection and feature-chapter structure. No additional structural changes were justified by the available evidence.

**Approval gate:** final fidelity implementation is complete. The content-strategy phase below is now implemented before navbar-page construction. Stop here for live visual approval of the homepage baseline; the next implementation phase is content-aware navbar/page work governed by the editorial and navbar documents.

## Content strategy and product architecture checkpoint

A comprehensive benchmark survey of established education publishers has been added to docs/editorial-content-strategy.md. The survey covers story formats, headline/dek patterns, editorial length bands, author/date/read-time treatment, evidence and sourcing, internal linking, SEO, image/editorial presentation, engagement features, newsletters and contributor/first-person models.

The survey includes Edutopia, Education Week, Tes, Chalkbeat, EdSurge, The Hechinger Report and The Ken. It distinguishes benchmark evidence from Staffroom Review's own standards and does not treat SEO word count as a ranking formula. Google explicitly states that there is no preferred word count; Staffroom's word bands are editorial planning targets.

The implementation now includes:
- data/editorial.js with strong, expandable placeholder propositions for newsletters, blog posts and held editorial-team features.
- /newsletter as a dedicated newsletter landing page for The Staffroom Letter.
- /blog as a dedicated lightweight editorial/blog landing page for Staffroom Notes.
- routed story/feature link support in the shared Story and Feature primitives.
- visible footer navigation to Newsletter and Blog.
- responsive page styles that reuse the existing Staffroom visual system without altering homepage breakpoints.

### Content expansion sequence

1. **Content system now:** editorial formats, headline/dek rules, length bands, SEO/author/date model, internal linking, imagery, newsletter model, blog model and held-content workflow.
2. **During each navbar-page build:** before visual approval, use production-quality story headlines, deks, format labels and realistic metadata in that page's cards.
3. **After page-family approval:** expand **every visible eligible story in the target page/section** into full article bodies using the documented format-specific length bands and complete sourcing, author metadata, links and structured data. Do not release a partial “priority-story” subset.
4. **Before publication:** editorial, accessibility, metadata, image-rights and indexing QA.

This sequencing prevents short placeholder copy from becoming the de facto editorial style while also preventing premature full-article production before the relevant page architecture exists.

### Specialist-page checkpoint

The newsletter and blog landing pages are intentionally implemented now so their information architecture exists before the main navbar is expanded. Their placeholder copy remains editorially expandable and is not being presented as final published reporting.

**Approval gate:** content strategy, placeholder content architecture and specialist landing pages are implemented. Stop here for live visual review of the new /newsletter and /blog pages before continuing with the main navbar page sequence.

## Stories page — implementation checkpoint

The first navbar page, Stories, is now implemented using the Family 1 editorial-publication architecture defined in navbar-architecture.md.

The page contains:
1. A large opening feature.
2. A Latest Stories sequence using distinct image-led story packages.
3. An Editor's Selection area with a more spacious two-story treatment.
4. A denser More Stories stream.
5. A quiet archive/closing section.

The visible story propositions use the editorial content standards: stronger full-length headlines, informative deks, explicit format labels and representative reading-time metadata. Full article bodies remain deferred to the documented article-body stage after the page family is structurally approved.

The shared Feature primitive now supports optional story metadata, while the existing Story primitive supports routed links and metadata. The primary Stories navigation link and footer link now resolve to /stories; other navbar links remain on their existing placeholder destinations until their individual page phases.

**Approval gate:** Stories implementation is complete. Stop here for live visual review and approval of the Stories page before proceeding to Teachers.

Deployment note: the first consolidated Stories-head deployment exposed a mobile-navigation data-mapping mismatch. The Header component has now been corrected so both desktop and mobile navigation render the new route objects consistently; the subsequent Git-triggered production deployment is the verified build for this checkpoint.

## Teachers page — implementation checkpoint

The second navbar page, Teachers, is now implemented as the first Family 2 topic-led editorial hub.

Its composition is deliberately different from Stories while remaining within the same Staffroom visual system:
1. Large teacher-focused opening feature.
2. Teacher Voices rail with two lived-perspective stories.
3. Teaching in Practice three-column story grouping.
4. The Working Teacher series block with a denser two-column stream.
5. A quiet closing newsletter pathway.

Visible stories use the editorial content standards: production-quality headlines, informative deks, explicit format labels and representative reading-time metadata. Full article bodies remain deferred until the approved page-family reaches the Article Body Expansion stage.

The Teachers primary navbar and footer links now resolve to /teachers. Other unbuilt navbar destinations remain unchanged until their individual phases.

**Approval gate:** Teachers implementation is complete. Stop here for live visual review and approval of the Teachers page before proceeding to Classrooms.

## Classrooms page — implementation checkpoint

The third navbar page, Classrooms, is now implemented as the second Family 2 topic-led hub. Its hierarchy is intentionally different from Teachers: a dominant classroom observation feature, a smaller visual-story counterpoint, an Inside the Lesson scene-led grid, a denser Teacher Notebooks stream, and a quiet closing pathway.

The visible story propositions use production-quality headlines, deks, explicit formats and representative reading-time metadata in line with docs/editorial-content-strategy.md. Full article bodies remain deferred until the approved page family reaches the Article Body Expansion stage.

The Classrooms primary navbar and footer links now resolve to /classrooms. Other unbuilt navbar destinations remain unchanged until their individual phases.

**Approval gate:** Classrooms implementation is complete and approved. Stop here before proceeding to Schools.

## Schools page — implementation checkpoint

The fourth navbar page, Schools, is now implemented as the third Family 2 topic-led hub. Its composition shifts emphasis from classroom activity to school culture and institutional life: a dominant opening feature with a contextual side panel, a three-column Culture & Leadership grouping, a systems-focused two-column section, a long-read institution feature, school notebooks, and a quiet closing pathway.

The visible story propositions use production-quality headlines, deks, explicit formats and representative reading-time metadata in line with docs/editorial-content-strategy.md. Full article bodies remain deferred until the approved page family reaches the Article Body Expansion stage.

The Schools primary navbar and footer links now resolve to /schools. Other unbuilt navbar destinations remain unchanged until their individual phases.

**Approval gate:** Schools implementation is complete. Stop here for live visual review and approval of the Schools page before proceeding to Ideas.

## Ideas page — implementation checkpoint

The fifth navbar page, Ideas, is now implemented as the first Family 3 destination. Its composition shifts from topic-led discovery toward ideas, interpretation and long-form reading: a signature essay opening with a contextual note, a three-column set of arguments, a long-read feature package, a quieter small-ideas stream and a restrained closing pathway.

The visible story propositions use production-quality headlines, deks, explicit formats and representative reading-time metadata in line with docs/editorial-content-strategy.md. Full article bodies remain deferred until the approved page family reaches the Article Body Expansion stage.

The Ideas primary navbar and footer links now resolve to /ideas. Other unbuilt primary destinations remain unchanged until their individual phases.

**Approval gate:** Ideas implementation is complete. Stop here for live visual review and approval of the Ideas page before proceeding to World.

## World page — implementation checkpoint

The sixth navbar page, World, is now implemented as the second Family 3 destination. Its composition keeps the literary, spacious Family 3 rhythm while shifting the content lens to comparative and international education: a signature long-read opening, three perspective-led stories, an extended Beyond the Staffroom feature, field notes and a restrained closing pathway.

The visible story propositions use production-quality headlines, deks, explicit formats and representative reading-time metadata in line with docs/editorial-content-strategy.md. Full article bodies remain deferred until the approved page family reaches the Article Body Expansion stage.

The World primary navbar and footer links now resolve to /world. Other unbuilt primary destinations remain unchanged until their individual phases.

**Approval gate:** World implementation is complete. Stop here for live visual review and approval of the World page before proceeding to Voices.

## Voices page — implementation checkpoint

The seventh navbar page, Voices, is now implemented as the final Family 3 destination. Its composition centres first-person and human perspective: a signature voice opening with contextual framing, an offset three-story collection, a quote-led profile feature, a quieter Voice Notes stream and a restrained closing pathway.

The visible story propositions use production-quality headlines, deks, explicit formats and representative reading-time metadata in line with docs/editorial-content-strategy.md. Full article bodies remain deferred until the approved page family reaches the Article Body Expansion stage.

The Voices primary navbar and footer links now resolve to /voices. The Family 3 primary-page sequence is complete; the next phase is specialist navigation refinement followed by site-wide navigation verification.

**Approval gate:** Voices implementation is complete. Stop here for live visual review and approval of the Voices page before proceeding to the specialist-navigation phase.


### Deployment retry — October 2, 2026
A fresh Git commit has been pushed to re-trigger the connected Vercel production deployment after the previous deployment window appeared exhausted. Verify the resulting production deployment before treating Schools as live.


## Authorial voice + evidence integration checkpoint — October 3, 2026

The article-production workflow now uses six distinct authorial voices defined in `docs/editorial-content-strategy.md`. Each story receives one voice plus story-specific variation choices before drafting. Voices are deliberately non-formulaic: repeated openings, rhythms, subhead patterns and endings are prohibited.

Full-length homepage production also now requires authentic, attributable evidence and case studies wherever suitable. India-centric sections should preferentially use verified Indian studies, official data, documented schools/programmes and reported cases. International sections should use relevant international evidence and cases. Research and case material must be integrated into the narrative rather than added as generic evidence paragraphs.

The previous bottom-of-article provenance/disclaimer blocks are removed from the reader-facing article experience. Transparency and verification are handled through accurate bylines, sourcing, editorial metadata and the publication's future AI & Editorial Policy page.

**Current live checkpoint:** Homepage Section 3 — “Recommended for teachers” — has now been completed as one atomic content release. Every visible story card in the section has a canonical article route and a complete Staffroom-generated body, with human-written content remaining the only explicit exception. Stop here for live editorial approval of the complete Section 3 release before beginning Section 4.

## Chronological authorial-voice rotation — December 21, 2026

The six authorial voices are now allocated in a chronological rotation for new full-length stories covered by the system. The canonical assignment ledger is `docs/authorial-voice-rotation.md`; do not infer the next voice from subject fit, publication order or an unapproved headline.

Initial allocations:
1. Voice 1 — The Quiet Observer: Enterprise Showcase (working descriptor; final title pending explicit approval).
2. Voice 2 — The Systems Mapper: Child labour query (working descriptor; final title pending explicit approval).

The next assignment is Voice 3 — The Human Portraitist. Continue through Voices 4, 5 and 6, then return to Voice 1. Existing historical assignments are not retroactively changed. For human contributors, the assigned voice guides editorial structure and emphasis but does not replace the contributor's individual vocabulary, syntax or linguistic idiosyncrasies.

**Approval boundary:** Do not replace either working descriptor with a proposed headline, final title, slug or public-facing metadata until the editor explicitly approves the title.

## Story Management & Verification System — implementation checkpoint

The story-management phase has now been implemented as a reusable editorial system rather than a one-off document set.

Implemented:
- `data/story-registry.js` — canonical story index with permanent Story IDs, provenance, sections, formats, tags, excerpts, summaries, placement references and URL state.
- `lib/story-verification.js` — retrieval, overlap flagging and registry integrity checks.
- `docs/story-management-system.md` — operating procedure for AI-written, human-written and collaborative stories.
- `docs/story-mastercopy.md` — human-readable inventory of the current story propositions.
- `docs/story-archive.md` — separate removal/retirement register.

### Mandatory future story workflow

1. Create/receive the story.
2. Create its master Story ID and metadata.
3. Retrieve related existing and archived stories.
4. Check duplicate concept, material overlap, placement/format mismatch and potential contradiction.
5. Review any material matches before publication.
6. Follow the editor's decision: revise, reposition, keep distinct or explicitly override.
7. Record the verification result and any override.
8. Publish/upload and then record the real canonical article URL.

The verification layer is advisory. The editor is the final authority and may override a positive match.

### Initial inventory

The registry was seeded from the current homepage/content data, all seven implemented navbar-page data files, newsletter/blog placeholder content and held editorial features. Existing repeated concepts were consolidated into one master record where the underlying story is the same; genuinely distinct editorial packages remain separate.

Two existing editorial-state mismatches were retained as explicit registry notes rather than silently changed: `The Invisible Curriculum: Everything Teachers Teach Without Meaning To` and `What Good Teaching Looks Like Up Close` are marked `hold` in editorial source data while their current Ideas presentation exposes placeholders.

**Approval gate:** Story Management & Verification is implemented. New story upload/publication work must now use this workflow before the next content-expansion phase proceeds.

## Newsletter delivery system — implementation checkpoint

The weekly Staffroom Letter delivery system is implemented.

Implemented:
- `data/newsletter-config.js` — cadence, audience split, threshold and approval policy.
- `data/newsletter-workflow.js` — weekly issue state with two approvals and a manual send-armed switch.
- `lib/newsletter-system.js` — weekly story curation, balance validation, premium overlap checking and Free/Paid email rendering.
- `app/api/newsletter/subscribe/route.js` — free subscriber capture into Resend Contacts.
- `app/api/newsletter/cron/route.js` — guarded weekly Resend Broadcast delivery.
- `vercel.json` — Sunday 09:00 IST weekly Cron.
- `.env.example` — required deployment configuration.
- `docs/newsletter-system.md` — operational documentation and one-time setup.

The subscriber database is provided by Resend Contacts at the free starting stage; no second database service is required.

**Approval gate:** the code and documentation are implemented, but live sending remains disabled until the Resend account, verified sending domain, segment IDs and Vercel environment variables are configured. The workflow begins with `sendArmed: false` and cannot send without both approvals, both checks and explicit activation.

## Events specialist destination — implementation checkpoint

The next header destination after the seven primary editorial pages is now implemented as Events.

Implemented:
- `data/events.js` — proposed programme and event-format content model.
- `app/events/page.js` — dedicated Events landing page.
- Events-specific responsive styling in `app/globals.css`.
- Header and footer routing to `/events`.
- `docs/events-architecture.md` — specialist page specification.

The page uses proposed event concepts marked "Coming soon"; no real dates, speakers, venues or ticket claims have been invented.

**Approval gate:** Events implementation is complete. Continue only after visual approval of the Events page, then finish the remaining specialist-navigation destinations.


## Analytics dashboard — implementation checkpoint

The approved analytics phase has been inserted before the remaining specialist More destinations. The measurement framework is now documented in `docs/analytics-architecture.md`.

### Step 1 — Measurement framework

Implemented:
- analytics measurement contract
- audience, content, search and engagement metrics
- Staffroom section/product/format taxonomy
- rule-based editorial recommendation framework
- measured/derived/unavailable/insufficient/recommendation truth states
- privacy and private-dashboard boundary
- free-tier provider strategy and future data-layer boundary

**Approval gate:** measurement framework is complete. Stop here and verify the documentation checkpoint before implementing collection, authentication or dashboard UI.

### Next step

Add the production analytics collection foundation and event/content taxonomy. Verify that real production data is being received before building private authentication or the dashboard interface.


## Analytics collection foundation — implementation checkpoint

The first collection layer is now implemented before private authentication or dashboard UI.

Implemented:
- reusable GA4 tracker at the root layout
- deferred third-party script loading
- route/page grouping
- editorial content-selection events from shared Feature and Story primitives
- search-term capture from the existing search query pattern
- newsletter subscription-success event
- scroll-depth milestones
- GA4 measurement ID configuration in `.env.example`

The implementation is intentionally conditional: if `NEXT_PUBLIC_GA_MEASUREMENT_ID` is absent, no analytics script or tracking runs. This preserves the existing site behaviour until the production property is configured.

**Dashboard presentation requirement:** before dashboard UI implementation, docs/analytics-architecture.md now defines a high-tech visual system using KPI cards, ring/donut charts, bar charts, trend/area charts, sparklines, funnels, heatmaps and editorial recommendation cards. Tables remain supporting detail only; a table-only dashboard is explicitly out of scope.\n\n**Approval gate:** stop after production build and live data verification. Do not begin private authentication until the editor confirms the collection layer is working.


## Analytics private access — implementation checkpoint

Private analytics access is now implemented with Clerk for Next.js 16, including the root `proxy.ts`, Clerk provider, sign-in/sign-up routes and a server-side single-account allowlist on `/analytics`. The dashboard remains visually specified but not yet built; its required high-tech visual system is documented in `docs/analytics-architecture.md`.

**Required configuration before approval:** connect Clerk through Vercel Marketplace, configure the editor's Clerk account, and set `ANALYTICS_ALLOWED_EMAIL` in Vercel Production to the exact authorised account email. Verify unauthenticated, authorised and unauthorised access on production.

**Approval gate:** once private access is verified, build the analytics dashboard shell and visualisation system. Do not proceed to editorial intelligence until the shell is visually approved.

## Current public-site and analytics state — verified October 27, 2026

The public editorial architecture includes the homepage, Stories, Teachers, Classrooms, Schools, Ideas, World, Voices, Newsletter, Blog, Events and Podcasts. Live checks on October 27, 2026 confirmed successful responses from `/events` and `/podcasts`. The dedicated `/learning` and `/visual-essays` routes currently return 404 and remain unbuilt; do not represent either as complete or point either to a misleading placeholder destination.

Clerk-protected private analytics access and the dashboard shell are implemented. Live GA4 activation remains deferred; missing GA4 configuration does not block public webpage or story-content work. Dashboard values must remain explicitly unavailable/insufficient until real data is connected, and no test values may be presented as production measurements.

### Shared article-page system — implementation checkpoint

The next technical dependency for full-length content is now implemented.

Added:
- data/story-articles.js — separate canonical article-body content layer keyed by permanent Story ID.
- app/stories/[slug]/page.js — shared article route and publication surface.
- app/stories/[slug]/story.module.css — responsive Staffroom article presentation.

The article route:
- resolves the canonical story through data/story-registry.js;
- renders only published and updated stories;
- requires a corresponding article-body record;
- generates title, description, canonical URL and article Open Graph metadata from the registry;
- supports paragraphs, subheads, pull quotes, lists, inline images, source notes and source lists;
- provides a related-reading section using other published articles;
- preserves the Staffroom header/footer and responsive public-site system.

Placeholder, hold, draft and other non-public records intentionally return not found rather than exposing unfinished articles.

**Approval gate:** article-page infrastructure is implemented. Before full-length content production begins, visually review the shared article template. After approval, content production starts one complete target page/section at a time, beginning with the homepage section sequence.

### Full-length content production sequence

1. Homepage story set.
2. Stories.
3. Teachers.
4. Classrooms.
5. Schools.
6. Ideas.
7. World.
8. Voices.
9. Specialist content products and the remaining More destinations.

For each target page/section, finish **every visible eligible story card** before starting the next target. Stories whose primary section is elsewhere are still included when visible in the current closure unit. Human/editorial-designated stories remain separately supplied by the human editor/contributor; Staffroom-designated AI work can be drafted by the build workflow. Every story follows Story Intake and Verification before publication.


### Authorship clarification & staged Homepage content production — October 3, 2026

For full-length article production, the Story Registry's byline/provenance state is authoritative:
- Stories carrying a **Staffroom Review** byline, or stories with **no visible byline**, are Staffroom-generated production pieces and their full-length bodies may be written by the AI-assisted build workflow, subject to Story Intake & Verification and editorial QA.
- **Long Read** stories carrying an **Editorial** byline are human/editorial-authored. The build workflow must not invent or expand their manuscript; supplied copy must come from the Editorial Team.
- This distinction applies to article-body production regardless of page placement.

### Homepage full-length production gate

Homepage article expansion is an **atomic section-closure process**. Implement **one homepage section at a time**, and in that implementation step complete **every visible story card in the target section** that is eligible for Staffroom/AI drafting. Do not release a section with partially written or unroutable cards. The only exception is an explicitly human-written/editorial-designated story that the editor has asked to supply separately; that story remains a documented human-content dependency rather than an invented manuscript.

For each section:
1. Enumerate every visible story card in the target section, including stories whose primary section/ownership belongs elsewhere.
2. Inspect the canonical Story Registry record and visible byline/provenance for each card.
3. Run Story Intake & Verification for every target story, including duplicate concept, material overlap, placement/format mismatch and contradiction checks.
4. Assign and record the six-voice choice plus at least two story-specific variation choices for every Staffroom-generated story.
5. Reserve/check weekly sources and page-level opening mechanisms before drafting; no underlying source may be reused within the same editorial week unless explicitly flagged for editorial review.
6. Expand every eligible Staffroom/AI-designated story to its documented format band; do not fabricate human/editorial manuscripts or case studies.
7. Wire every completed story to its canonical /stories/<slug> route with metadata, imagery, source notes and required internal/related links.
8. Verify registry → canonical URL → article body → live route for **every card**, and verify desktop/tablet/mobile navigation.
9. Deploy the whole section as one release and stop for live editorial/content approval.
10. Do not begin the next section/page until the preceding target section/page is explicitly approved.

A story may be placed on multiple pages, but the section currently being closed is the unit of implementation and approval. A live page may contain other placeholders only outside the target closure unit and only where they are not presented as completed/live stories.

After all homepage sections are approved, proceed to the next implementation step: create the reader-facing AI & Editorial Policy page, followed by the contributor Honour Code, before beginning the next page's full-length content sequence.

## Weekly editorial QA and live-card integrity — October 3, 2026

The staged writing process is page-section based, and QA is also **page-wide and week-wide**. Before approving each section, run:
- six-voice assignment and variation check;
- weekly source-ledger check: no underlying source reused within the same editorial week;
- opening-collision check across stories in the section and against other stories updated that week on the same page;
- authentic case-study/evidence check;
- registry → canonical URL → article-body → live-route check for every live card;
- mobile/tablet/desktop link verification.

Chronological production permits placeholders **outside the target closure unit**. Within the target section/page, every visible story is either fully released or explicitly identified as awaiting separate human-written content. A story presented as live must never resolve to a 404, placeholder body or incomplete route.



### Canonical article-body store rule — October 6, 2026

All publishable article bodies must live in the single canonical `data/story-articles.js` store keyed by permanent Story ID. Temporary or section-local article files must not be used by production routes or left as competing sources of truth. A staged content change is not considered released until its records are merged into the canonical store and the shared article loader resolves them directly.

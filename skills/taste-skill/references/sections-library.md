# Section library

Read `compose.md` before the first page. Choose by content; open the recipe's detail file (below) for full markup, sizes, copy limits, mistakes. Place pages: `sections.md` section 4.

<!-- recipe index -->
[Navigation](#navigation) · [Heroes](#heroes) · [Proof](#proof) · [Features](#features) · [Photos, rooms, services, people](#photographs-rooms-services-and-people) · [Content kinds](#sections-for-a-kind-of-content) · [Price & questions](#price-and-questions) · [Closes](#closes) · [Compositions](#compositions) · [Footers](#footers) · [Page plans](#page-plans) · [Worked families](#worked-families)
<!-- end recipe index -->

## What every recipe assumes

- **Frame.** 1440: `.wrap` 1280 x80, gutter 24, h1 84, h2 56; 390: 342 x24. Content-tall sections, h2 first, `--padt`/`--padb` (`layout-v4.md` §2); sizes = content, never a screen to fill. Missing values become tokens.
- **Splits.** Top edges aligned; text first in markup and on phones, mirrored included.
- **Cards.** Quiet roles + `cards.md` placements; repeated items stay open (picture may top title). Priced plans/goods/rooms/documents: flat `.card--boxed`/`.card--plan` if bounded. 16px corners, 1px edge/tint, no resting shadow; 24px padding/gaps (20 phone). Lists separated by space; hairlines only tables/definitions/fields/footer top.
- **Grounds (tech).** One effect + one card group's still grounds (`effects-usage.md`). "Card ground" = dealt id, own seed per panel; "effect" only in hero or the one `[data-visual]` frame. Other frames: `.frame--lit` plain, flat `--g-alt`, photograph or diagram. Product/service/place: flat.
- **Fragments:** paste `assets/ui/<name>/fragment.html`, rewrite all names/numbers/apps/logos (`data-ui-load` = draft only). `.stage` at true size (`meta.json` `size`/`fluid`), never scaled, recipe place else `meta.json`'s. `.fit` only if it fits: 324 (2x2@1024), 256 (span-4). Edge rule at 1440/1280/1024/768: 24px clear or cut 24px+ faded (move `--ax`/`--ay`). Phone: 16px in, top `--ay-sm` (24).
- **Motion.** Fragments hold finished pictures; a looping group has a pause button, loops at most once (lead loops, rest still/hover). Timings `motion.md`.
- **Classes.** Kit markup (detail files); scoped rules in the page `own-css` block (`compose.md`).
- **Pictures.** `photos.md` ladder; project/room/product may carry one fact line (`copy.md` rule 1).
- **Names** in examples (Ferrow, Rotaro, Kestrow, Ledgewick, Clausewise, Fenn, Halden...) are invented — copy the writing, never the words. Proof/quotes/customers/figures only from the brief (`copy.md`).
- **Logo/buttons/links.** `.nav__logo`: client SVG else dealt mark+name (same in footer). Buttons: dealt look (`<html data-buttons>`); nav action `.btn.btn--primary`, one button height (`system.md` Nav). Links → `#ids`, logo `#top`, Contact `#contact`; Privacy/Imprint → written pages or omitted.

# Navigation

Detail: `sections-library-nav-heroes-proof.md`. Bar (`system.md`): fixed, opaque, 72px (56 phone); panel after 150ms hover (fade+6px drop); clicks navigate, never `preventDefault`. system.js owns sheet/Esc/`aria-expanded`. Direct links suffice; panels only for related groups.

## nav-mega

6-12 feature pages/product lines. 4-6 one-word links (`.chev` openers only), Sign in (accounts), primary. Menu: 2-3 `.menu-col.span-3` (3-4 links, grey ≤30 chars) + `a.menu-card.span-3` to x1360 (`.panel` 160px, still `.at-corner` fragment). Small menus plain. No icons/vague labels.

## nav-cards

2-4 products as picture cards: three `a.menu-card.span-4` (410), `.panel` 200px, fragment `.at-corner` in `.stage.stage--fade-br` or filling photograph; `.t-card` title, grey line ≤52 chars. Place: 411x308 (4:3), name 16/500, price from. Phone: rows, picture hidden. Seed per card, equal heights.

## nav-centre

Quietest bar (`header.nav.nav--centre`): words page-centred, logo left, action right; 4-5 words, never wrapping at 1024; small menus as nav-mega.

## nav-split

Visited places (`header.nav.nav--split`): links left third, logo (28px display) centred, actions right third; ≤4 words. Menu: 3-4 `a.menu-card.span-3` photographs (place 302x227 4:3), name + price from, no UI fragments. Primary + ≤1 real plain word. Place phone sheet adds street + week's hours.

# Heroes

Ten heroes + place hero with numbers: `layout-v4.md` §3 — paste dealt `assets/layout/hero-<id>.html`, rewrite words/pictures. Detail: `sections-library-nav-heroes-proof.md`.

- **Copy:** h1 category+buyer/place 2-8 words; sub-line ≤22 words, one hard fact (place 80 chars + hours); primary verbatim in nav/close/phone bar; one quieter action (place none).
- **Pictures:** in-use/place/people photo; app `.device` 280x570 (8/32, phone fragment); web app `.frame--split` (`window` 56/56 + `.at-over` piece); tech `data-print`. Store buttons as text.
- **Window heroes:** ≤2 rewritten pieces, main may loop (tech + pause), second still; never tilted/scaled/sample/floating.
- **Dimension drawing:** `figure.drawing` (`starter.html`), proportional SVG side view, 2-3 `.dim` in `span.drawing__dim`; no art → `subskills/illustrate/SKILL.md`.

# Proof

Absent brief proof: omit the section, never invent. Detail: `sections-library-nav-heroes-proof.md`.

## logo-row

Real customers docked under hero (software/product only): `p.t-small.muted` 24px above `.logos` x80-1360, ≤6 logos 28px, own SVG full colour (`icons.md` 7). Still, no marquee/band/fade/tiles (MO-57). Phone hidden unless hero ends by H-24-bar (then 3-col grid).

## quote-stat

Named change + brief number in the result section: `figure.quote.span-8` + `div.stat-aside.span-3.start-10`; blockquote 28px ≤40 words; `div.person` (never `figcaption`) 40px face/logo; `p.t-stat` 38/28 + ≤8 words. `fx-stat` only as the effect.

## customer-proof-row

Three named customers, measured result each: `.section-head--row`; three `article.card.span-4` — logo 28px/`p.t-card`, title ≤7 words, "Read the story", flush `stat` `.at-corner.to-edge` (24/40, fill); service: work photo. First loops (tech). No carousel/%-counts.

# Features

Detail incl. app-frame CSS: `sections-library-features.md`.

## product-statement

[Example](../assets/own/meter-portrait.html) Products only, never place/same-width-hero-follow. h2 `span-8` 48px ≤4 lines (ink + `.muted`); `.frame.frame--hero` `span-12` 2:1, cut-out ≥64px clear; three `span-4` facts (28px+unit). Tech: render/object, facts lower-left. No photos: stand-in/HTML output; 3D `data-product`.

## features-2x2

[Example](../assets/own/walk-export.html) Four equal features + small visuals (one leads → bento). Grey h2 ≤8 words; four `article.card.card--row.span-6`, two boxes deep: verb+object title, ≤18-word lines, panel 336px `.stage.stage--fade-b` — `chat`/`search`/`stat` `.at-rise.fit`, stacks low/cut, `toggles` `.at-right.to-edge`, `window` `.at-corner` 24/28, or diagram. Never `calendar`/`doc`/`code`. Tech: seed/panel, `drift:0`, first loops.

## bento

Main + four small: `span-8`+`span-4`, then three `span-4`; `--p-h` 336px. Wide: `window` 40/48 or `files` `.wide` 680px. Small (`.fit` 256): `chat`/`search`/stack `.at-rise.fit`, `toggles` `.at-right.to-edge`, `stat`/`notify`/`cursor` 24/40; `voice` = loop. Wide loops only; no `calendar`/`doc`/`code` small.

## split-text-left

One job beside its picture. Text `span-5` (h2 job+result; sentences ≤22 words in picture order; ≤3 facts; one `.link`); `.frame.frame--split.span-6.start-7` 5:4, main cut by bottom: `window` `.at-corner.to-edge` 56/56, narrower `.at-rise.to-edge`, short `.at-rise.fit` 40px; result (`cursor`/`notify`) `.at-over` lower-right (24/-40). Product/service: `.frame--photo` 628x471. One loop; no button pair.

## tabs-tour

[Example](../assets/own/chapter-stage.html) 3-6 uses, one frame. Left `span-5`: head + `div.tabs[role=tablist]` (`button.tab`, `aria-controls="tab-1 screen-1"`); right `.frame.frame--split.span-6.start-7`, slot/tab (rest `hidden`), fixed height. Labels verb+object 2-3 words. Phone: wrap; frame 48px under panel. Shown loops only.

## chapter

One area in depth; 2-4 series share layout. h2 `span-5`; lead ≤22 words + `.link` `span-6 start-7`; `.frame.frame--hero` 16:7 (screen `.at-rise.to-edge` 64px + action `.at-over`); four `div.span-3` name+line. One loop, alternate in series. No tilted/faded fragments.

## app-frame

List + selected item, one window. List `window`; open `diff-review`/`chat`/`doc`/`pipeline-board`|`terminal-run`/`calendar`. Rows `.ui-win__who`/`__sub` + own-state chips; 9+ rows, 24+ diff lines; panes overflow, fade cuts. `.ui.app` 560px (640/480), 5fr/7fr (4/8 mid; stacked ≤252px list; open-only phone). CSS in detail. One box; extra piece `.at-over` open pane; open loops, list still.

## steps

Three real steps only. Head holds count; three `article.card.card--row.span-4` (`span.step-num`, title, lines, panel 336px, bento-small placement). Never `calendar`/`files`/`doc`/`cursor`. First loops. No arrows/stairs.

# Photographs, rooms, services and people

Detail: `sections-library-photos-services.md`.

## photo-band

`section.photo-band.photo-band--bleed` ≥80% screen, `img` layer; h2 ≤8 words + optional `.link` on calm side (`--left`/`--light`). No scrim/gradient/box. Tech film muted + pause. Phone: calm crop or words below.

## photo-pair

[Example](../assets/own/bean-journal.html) Two photos (in/out, detail/whole, two cases): h2 + line; two `span-6` 4:5/4:3, one ratio/light; fact line may distinguish projects. Phone stacked. Grades must match; copy adds, not describes.

## line-up

[Example](../assets/own/coffee-service.html) Models/sizes + price from: `.section-head--row`; three `a.tile.span-4` (four `span-3`) — cut-out `--g-alt` 32px in/one-angle photo, `h3`, "from €1,290", facts. One scale/angle; all pictured or none. No checks/badge. Phone stacked/two-up 165.

## rooms-list

Rooms/cabins/studios. Place: `sections.md` §4; services same tiles — 4:3 photo, name, facts, price+season, "Book this room". No plan cards/season-less prices/alternating sides.

## services-list

Line + price from each, list beside work photo (never icon cards): `span-5` `ul.rows` (name/`<p>`/`span.rows__value`) + `.link`; photo `span-6 start-7` 4:5/4:3. >8 rows → link page.

## peek-list

Photo follows row (pointer/focus/tap); own photo per row else services-list. `.grid[data-peek]`: 3-6 `li[data-peek-to]` `span-5`; one `img[data-peek-for]`/row `span-6 start-7` (rest `hidden`); system.js swaps. Phone tap selects.

## people-row

Brief's real team: four `.tile.tile--portrait.span-3`, 4:5 portrait, `h3` name, role, one line. Phone two-up 165. No stock/invented faces; one light/ground; ≤8.

# Sections for a kind of content

Detail: `sections-library-content-types.md`.

## integrations-grid

Real logos, own colours (`icons.mjs fetch`). ≤8 tools: four `article.card.card--row.span-6` panel 336px (`integrations` low 380px, `files` `.wide` 680px, `hub-tools`). 9+: `.frame` `span-12`, eight 72px tiles, no "See all". Feeds-product → `fanin-warehouse`/`hub-tools` card. First loops (tech).

## calendar-frame

[Example](../assets/own/counter-calendar.html) Real month/dates (tech): split, frame `min-height:600px`, `calendar` alone `.at-rise.fit.to-edge` 48px (≤440px). Set `data-month`, `.is-out` leads, `data-d`, `data-start`/`end`, one `is-mark`, three `[data-ev]`; `is-today` current month only.

## timeline-rail

[Example](../assets/own/field-observations.html) Four dated moments (never place): `ol.grid.rail` four `li.span-3` — `.panel` 200px, 1px rail, 8px still dot (newest `--accent`), date/title/≤10 words. Phone vertical. ≤1 loop (newest, tech).

## menu-in-type

[Example](../assets/own/meter-contents.html) Live-text menu/prices: item+price one row; weight/size goods show unit; may stand alone. No ragged prices, mixed currencies, PDF/image-only menus, unrelated strips.

## visit-map

[Example](../assets/own/ridge-notebook.html) Where/when/how + 2-6 fact rows (parking, dogs, step-free, check-in). Place visit: `sections.md` §4; this gives the map. `<address>` (brief street+district, else district), `dl.hours[data-tz]`, given contacts only, directions (district: "See the area"; town: none). `fx-map` only for brief streets; else shopfront photo. No embeds; credit in footer.

## booking-form

Booking request (system booking → its link is the button). Split text + form `--g-alt` 48px (never over photo/glass), ≤6 fields (dates/guests/name/email), status/reply lines (`starter.html`, system.js). `data-endpoint` else reported `mailto:` `.example`. Visible labels, per-field errors, right type/autocomplete; no `type="date"` off-English. Button verbatim. No modal/dead success.

## client-slots

Brief-promised trailer/key art/screenshots/CAD/motion: finished-now frames, one-line swap. Slot comment `<!-- CLIENT FILE trailer: assets/client/trailer.mp4 (1920x1080, H.264, the 60 s trailer) and assets/client/trailer.jpg (its poster); stand-in poster: <spec>-<view>.webp -->`; report lists name/file/ratio/stand-in. Trailer `figure.frame.frame--photo.fit-screen` 16:9; file → `controls`/`metadata`/`<source>`, else none and no dead play (`a.ly-play` to brief's page only). Tech motion muted-loop+pause, never sound. Screenshots 3-5 distinct 16:9; CAD split/full or dimension drawing; key art fills hero.

# Price and questions

Detail: `sections-library-price-closes.md`.

## pricing-three

Three plans, middle recommended: head + two-`role=tab` switch; three `.card.card--plan.span-4`, middle `.is-featured` "Most popular": name/who/`.price` "/month"/billing/button (primary middle)/5-7 lines. Subgrid ≥1024; one period → no switch. Fixed heights; true savings; subscriptions only.

## pricing-two

[Example](../assets/own/runner-plans.html) Free+paid/two prices; shared inclusions once (`span-4` head+list+`.link`); plans `span-4 start-5`/`start-9`, recommended `.is-featured`. Buttons align.

## comparison-table

[Example](../assets/own/exposure-pairs.html) Options row by row: `role=table` grid, feature `span-4`, options `span-4 start-5`/`start-9` (three `span-2`); `--g-main` header (primary = recommended); `.t-label` groups; 48px rows, 1px rules, check/dash/value. Phone: per-option blocks, no sideways scroll.

## faq

[Example](../assets/own/run-questions.html) Buyer questions near subject: split "Questions" + `.link` `#contact` (mailto/tel if given); `.faq__item`s open (folding: `system.md`). Questions ≤60 chars; answers <50 words, answer first.

# Closes

Main's last section; dealt band on section, heading in its text zone; repeat main action when it belongs. Detail + HTML: `sections-library-price-closes.md`.

## close-type

Final reason to act (skip repeat if decision above): action under offer, conditions in `.terms`. One button, no ground/chip beside headline; hero callback in headline.

## close-photo

Place/product/service: `.closing__cta.close--photo` head row (h2 ≤8 words + action), photo to links; place square crop on five columns. Phone: words/button, photo. Never hero crop.

## close-word

h2+button, then name across `.wrap` only if quiet plan deals a wordmark. Script fits size. Phone: name across 342. Never footer-repeated.

## close-split

`.closing__cta.close--split` (`data-side="end"` flips): `.close__panel` span-6 tinted 48px (h2, `.t-lead`, `dl.close__facts` ≤3 brief facts, button foot) + `.close__media` six. Phone: panel, photo ≥200px, facts stacked. Never hero photo.

## close-form

Booking form at close; hero bar choices carry here. Shop: order pad in first 3 sections, delivery/returns at close. `.closing__cta.close--form`: head 5 cols (h2 ≤88px), form tinted right 6; links 128px below. Never re-ask or drop hero dates.

# Compositions

Photos + words (PLAN suggests); steps/specs/controls → `compose.md`. Markup: `sections-library-compositions-footers.md`; `assets/layout/compositions.html` shows both widths.

- **split-7-5/5-7/6-6:** words + picture to foot; columns match copy. One brief line → compact row, never beside tall portrait.
- **mirrored:** `.grid--mirror`, picture left ≥1024, words first in markup; once/page.
- **list-tall:** list span-6/7 (`.rows`) beside tall photograph.
- **bleed-panel** (`comp-bleed`): photo layer, words on solid panel lower corner (`data-corner="end"` flips); once, never after hero.
- **edge-split:** words 5 cols, image to edge; repeats flip; phone photo first. **colour-half:** +`ground-brand`, ≤2, 4.5:1.
- **near:** `.near-stack`, 1-3 `.frame--near`, 8px inset/gap, `--photo-ink` readable.
- **item-row:** 3-5 named items; shared ratio if compared; `.stagger` editorial; phone swipe; season item `.ground-brand` once.
- **offset-pair:** 7+5 tops aligned. **three-up:** three span-4, one height.
- **strip/wall/story/row/side:** strip = process details (never under prices); wall = set; story = picture+prose; rooms → `sections.md`.
- **street-large:** street as visit h2 (`.type-moment`), then panel/photo split.
- **form-photo:** 7 cols heading→terms→form, 5 photo; never beside empty column. **form-band:** tinted, 5+7.
- **Statement:** rides h2/close heading; main-claim sentence alone ≤once (`.statement.section--thin`).
- **Grounds:** PLAN class on section (`layout-v4.md`).

# Footers

After main: name, supplied links, legal line. Detail: `sections-library-compositions-footers.md`.

## footer-columns

Base ground: company line, sitemap (column per 3+ links), legal row. Phone two-up. No invented links/icons/effects.

## footer-dark

`footer.footer--dark.ground-inverse`: company `span-4`, 3+-link groups, legal row; dark pages step darker. Phone two-up. No dark section above.

## footer-visit

`<footer class="footer footer--visit">`: name, visit link, supplied routes, legal line; address/hours stay in visit section. Sparse links wrap.

## footer-statement

Tech: statement ground on main's last section (`footer--statement`), heading+action in text zone; footer plain. One statement/page.

# Page plans

Content-first sketches; keep brief's printed frame. Detail: `sections-library-compositions-footers.md`.

- **Software:** open item + thread; state switcher; meter only on supplied rates.
- **Product:** configurator early; size/finish move drawing+price; ranges by dimension view; delivery/returns at close.
- **Gaming:** trailer hero if file exists; change switch; draw world sans art; dated devlogs; press-kit link+size.
- **Place:** week strip; photo pair when supplied; fee+booking/class; hours by address.
- **Service:** treatment↔fee; check-in→follow-up; brief people; answers; enquiry in reach.

Captions inside figures; menu columns sized for name+price on one row.

## Worked families

[All twenty](../assets/own/gallery-own-c.html) (table in `sections-library-compositions-footers.md`): parallel jobs, results spread, failed assertion, price choices, questions, route, timed entries, walks, output formats, source excerpt, controls, equivalent choices, steps, inventory, two cases, items for sale, house position, events, articles, one service.

[Reference pages and width changes](layouts.md)

## Detail Files

- `~/workspace/custom-skills/taste-skill/references/sections-library-nav-heroes-proof.md` — Nav/hero/proof in full; `muse.read` for those sections.
- `~/workspace/custom-skills/taste-skill/references/sections-library-features.md` — Features in full, incl. app-frame CSS; `muse.read` for feature sections.
- `~/workspace/custom-skills/taste-skill/references/sections-library-photos-services.md` — Photo/rooms/services/people in full; `muse.read` for those sections.
- `~/workspace/custom-skills/taste-skill/references/sections-library-content-types.md` — Content kinds in full; `muse.read` for those kinds/client files.
- `~/workspace/custom-skills/taste-skill/references/sections-library-price-closes.md` — Pricing/comparison/FAQ/closes + HTML; `muse.read` for those.
- `~/workspace/custom-skills/taste-skill/references/sections-library-compositions-footers.md` — Compositions/footers/plans/families; `muse.read` for those.

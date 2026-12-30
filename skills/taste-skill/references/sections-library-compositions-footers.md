# Compositions, footers and page plans — full recipes

Detail file for `sections-library.md`. Read the main file's "What every recipe assumes" first; it governs every recipe here. Open when arranging photographs with words (splits, bleed-panel, edge-split, colour-half, near, item-row, offset-pair, three-up, form-photo, form-band, statement), building a footer, sketching a page plan, or browsing the worked families table.

## Compositions

A composition arranges photographs with words. The PLAN suggests one where that is the material. For steps, specs, comparisons and controls, choose the form in `compose.md`. Keep the text on the wrap lines and choose a crop that shows the claim.

- **split-7-5, split-5-7, split-6-6**: the words and one picture.
  `<div class="wrap grid grid--top"><div class="span-7"> h2, lines, rows or a link </div><figure class="pl-photo span-5"><img ..></figure></div>`
  (5/7: `span-5` and `span-7`; 6/6: `span-6 start-7`). The picture runs to the foot by itself.
  Match the two columns to the actual copy. For a coffee counter, put “At the counter”, a line about the neighbour bakery, the espresso and filter prices and the hours on the text side. On the picture side crop a pour to that block's height. For a visit, use the address and weekly hours beside the entrance. For a booking, use the stay dates, guests and room beside its price, breakfast and cancellation terms. If the brief has only one line, use one compact row; never stretch a short line beside a tall portrait.
- **mirrored**: a split with `.grid--mirror` on the grid: the picture on the left at 1024 and up,
  the words still first in the markup. Once a page.
- **list-tall**: a list (menu rows, prices, hours, services) on span-6 or span-7 beside one tall
  photograph: the split markup with `.rows` in the words' column.
- **bleed-panel**: the photograph is the section's layer, the words on a solid panel of the page
  ground in its lower corner. Once a page, never right after the hero.
  `<section class="section comp-bleed" [data-corner="end"]><img class="layer" src=".." alt=".."><div class="wrap"><div class="comp-panel"><h2>..</h2><p>..</p><a class="link" href="#..">..</a></div></div></section>`
The photo compositions are shown at both widths in `assets/layout/compositions.html`.

- **edge-split** puts the words on five columns and the image on the remaining width to the screen edge. Repeating the section reverses the side. On a phone the photo leads.
  `<section class="section edge-split"><img class="edge-photo" src="counter.jpg" alt="Bread on the counter"><div class="wrap"><div class="edge-copy"><h2>The morning bake</h2><p>...</p></div></div></section>`
- **colour-half** uses the same markup with `class="section colour-half ground-brand"`. Put a heading, a short list and one action in .edge-copy. Use at most twice. Keep the ground’s own text colours and check for 4.5:1.
- **near** uses a .near-stack inside the section’s .wrap. One to three .frame--near figures each hold an image and a div with a heading and action on the calm corner. The inset and gap are both 8px. Set --photo-ink to the ink that reads on the crop.
- **item-row** places three to five named dishes, rooms, goods or projects inside the wrap. Use a shared ratio for goods that a buyer compares. Add .stagger for editorial pictures to align their tops and step their captions. On a phone swipe the row from the wrap line. Once per page the season’s item may take .ground-brand on its li.
  `<ul class="item-row"><li><img src="loaf.jpg" alt="A seeded rye loaf"><div class="item-caption"><strong>Seeded rye</strong><span class="fact-line">Wholemeal with sunflower seeds</span><span class="price">£4.80</span></div></li><!-- two to four more items --></ul>`

- **offset-pair**: two photographs of one subject on seven and five columns, tops on one line.
  `<div class="grid comp-offset"><figure class="media span-7"><img ..></figure><figure class="media span-5"><img ..></figure></div>` after the head.
- **three-up**: three photographs on span-4, one height, filling the row.
  `<div class="grid comp-three"><figure class="media span-4"><img ..></figure> x3</div>` after the head.
- **strip, wall, story, row, side**: a strip groups process details, never under a price list. A wall holds a set, a story pairs a picture with prose. For a row of rooms or rooms beside a heading see `sections.md`, Rooms.
- **street-large**: the supplied street as the visit's h2, set large (`.type-moment`, sections.md section
  4), then the split of the panel and the photograph.
- **form-photo**: one split of two top-aligned columns. The left seven hold the heading, the terms the guest needs
  before booking and the booking form, in that order; the right five hold one photograph that takes the block's
  height: `<div class="wrap grid grid--top"><div class="span-7"> h2, terms, the booking-form </div><figure class="span-5 ..">`
  `<img ..></figure></div>`. The form never stands alone in a column of its own beside an empty one (r10 Haus Alma:
  a six-column form under a heading on seven failed the edge check). At 390: the heading, the form, then the photograph.
- **form-band**: no photograph; the section on a tinted band. The heading and the terms on the left five columns, the
  form on the right seven: `<div class="wrap grid grid--top"><div class="span-5"> h2, terms </div><form class="span-7 ..">`.
  For **close-form**, see `sections-library-price-closes.md`.
- **Statement.** A text moment rides on an existing h2 or the close heading. Only a single sentence that carries the page's main claim may stand alone in `<section class="section statement section--thin">` with `.statement__text`. Use it at most once. Keep the moment host from its recipe.
- **Grounds.** Put the PLAN's ground class on the section itself (`layout-v4.md`).

## Footers

The footer follows main and contains the name, supplied links and legal line.

### footer-columns

**Job and use.** The quiet footer on the base ground: the company in one plain line, the sitemap,
the legal row. Software, products, services.

**At 1440.** Set the name beside the supplied routes and legal line. Use a column for three or more related links.

**At 390.** Columns two-up, the legal row stacked.

**Mistakes.** Filling a heading with invented routes; links to pages the build does not have; drawn or
coloured social icons; effects in the footer.

### footer-dark

**Job and use.** A dark ground for the company name and link columns.
Software and product (the one dark band at the end).

**At 1440.** `footer.footer--dark.ground-inverse`: `.grid` with the company block on
`span-4` (the mark and name at the item-title size), groups of three or more supplied routes, the legal
row. On a dark page system.css keeps it a step darker than the page with a hairline on top.

**At 390.** Keep the normal name size and set the columns two-up. Only a dealt large wordmark spans the footer.

**Mistakes.** A second dark section right above it.

### footer-visit

`<footer class="footer footer--visit">` (the checks read the class). Use the name, a link to the visit section, supplied routes and the legal line. The address, directions and hours belong together in the visit section. Sparse links wrap on phones.

### footer-statement

On a tech page apply the statement ground to the closing section (`class="... footer--statement"` on the last section of main). Keep the heading and action together in its text zone. The footer follows on its own ground as a plain `<footer class="footer">`: one statement a page, never one in the footer as well.

## Page plans

These sketches start with the content. Keep the frame printed for the actual brief.

### Software

An invoicing tool can show the open invoice beside the client thread. Give the visitor a switcher for disputed, due and paid invoices. Use a pricing meter only when the supplied rates support different outcomes. If a text moment is dealt, put it on the heading that explains the invoice.

### Product

A desk shop can put the configurator second. Size and finish change the desk drawing and the quoted price together. Put the measured height range beside a dimension view and the delivery and return terms at the close. A photograph of wood belongs with the finish it shows.

### Gaming

A sailing game can use its trailer in a film hero when the file exists. A tide switch can show what becomes reachable as the water falls. Draw the harbour if there is no supplied art. Give each devlog post its date and picture. Make the press kit a file link with its size.

### Place

For a pottery studio, put class times on a week strip. Use a photograph pair to show the workshop and a student's work where the brief supplies both. Give each class its fee and booking controls. Put opening hours and access beside the address.

### Service

For a clinic, match each treatment to the stated fee. Show the steps from check-in to follow-up, the people named in the brief and answers to patients' questions. Put the enquiry fields where the visitor can act.

Keep a project caption inside its own figure. Use a column sized for both menu name and price so they share a row.

### Worked families

[Browse the twenty sections together](../assets/own/gallery-own-c.html) or open a single example below.

| Content and worked example | Layout family | What it needs | Width |
|---|---|---|---|
| [Parallel jobs](../assets/own/run-waterfall.html) | Job waterfall | Start, duration, common clock | Wide |
| [Spread of results](../assets/own/build-distribution.html) | Distribution and figures | Intervals, counts and units | Content |
| [Failed assertion](../assets/own/failure-excerpt.html) | Code panel | Source, expected and observed value | Reading |
| [Price choices](../assets/own/runner-plans.html) | Pricing columns | Comparable unit and capacity | Content |
| [Practical questions](../assets/own/run-questions.html) | Question list | Short independent answers | Reading |
| [A route](../assets/own/ridge-notebook.html) | Map and facts | Named turns, scale or distance | Wide |
| [Timed entries](../assets/own/field-observations.html) | Timeline | Time and change at each stop | Reading |
| [Related walks](../assets/own/trail-editions.html) | Gallery | Distinct pictures and route lengths | Content |
| [Output formats](../assets/own/walk-export.html) | Feature grid | Example output and its use | Content |
| [One source excerpt](../assets/own/walk-extract.html) | Single quote | Exact passage and attribution | Reading |
| [Physical controls](../assets/own/meter-portrait.html) | Annotated object | A whole-object view | Wide |
| [Equivalent choices](../assets/own/exposure-pairs.html) | Comparison table | Shared conditions and units | Reading |
| [Physical steps](../assets/own/meter-sequence.html) | Steps | The part touched at each step | Content |
| [An inventory](../assets/own/meter-contents.html) | Inventory | Part, size or material | Reading |
| [Two cases](../assets/own/light-studies.html) | Paired cases | Evidence from each case | Content |
| [Items for sale](../assets/own/coffee-service.html) | Product shelf | Picture, name and price | Content |
| [A house position](../assets/own/roast-notes.html) | Editorial statement | A specific reason and consequence | Reading |
| [Upcoming events](../assets/own/counter-calendar.html) | Event list | Date, time and subject | Content |
| [Related articles](../assets/own/bean-journal.html) | Article list | Distinct subjects and thumbnails | Content |
| [One service](../assets/own/brew-counter.html) | Service split | A useful picture and serving time | Content |

[Reference pages and width changes](layouts.md)

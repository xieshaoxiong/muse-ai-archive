# Price, questions and closes — full recipes

Detail file for `sections-library.md`. Read the main file's "What every recipe assumes" first; it governs every recipe here. Open when building pricing-three, pricing-two, comparison-table, faq, or any close (close-type, close-photo, close-word, close-split, close-form). Holds the close HTML snippets.

## Price and questions

### pricing-three

**Job and use.** Software: three plans side by side, the middle one recommended, an optional
monthly or yearly switch.

**At 1440.** `.section-head` on the left line: "Pricing", one grey line, and the switch (two
`role=tab` buttons). 48px below, three `.card.card--plan.span-4`, the middle `.is-featured` with a
"Most popular" `.badge`. Each: the name, who it is for, the `.price` with "/month", a billing line
in both modes, a full-width button (`.btn--primary` only in the middle), 5 to 7 lines of what it
includes. From 1024 each card is a subgrid of its rows so buttons and lines align. If both billing periods are offered, each tab uses `aria-controls` to show its matching `role="tabpanel"` with the correct price and billing line. With one period, omit the switch.

**At 390.** One column in plan order.

**Copy.** Example, Rotaro: "Priced per restaurant. Try any plan free for 14 days."; Team: "For
restaurants with 15 to 50 staff", €59/month.

**Visual and motion.** Keep the plan still with an ink border. Its button changes colour on hover.

**Mistakes.** Cards that change height on the switch; a saving that does not match the prices; plans
for something that is no subscription (a product, a place).

### pricing-two

[Worked example](../assets/own/runner-plans.html)

**Job and use.** A free and a paid plan, or two fixed prices for a service; what both include said
once.

**At 1440.** `.grid`: on `span-4` the h2 "Pricing", a grey line, what every plan includes and a
`.link`; on `span-4 start-5` and `span-4 start-9` two `.card.card--plan` (name, who for, price,
button, 5 to 7 lines), the recommended one `.is-featured`.

**At 390.** One column.

**Mistakes.** Buttons at different heights; the every-plan list repeated in the cards.

### comparison-table

[Worked example](../assets/own/exposure-pairs.html)

**Job and use.** Plans or models, or the product against how the job is done today, row by row.

**At 1440.** `.section-head`, then rows of `.grid` with `role=table` and its roles: the feature on
`span-4`; two options on `span-4 start-5` and `span-4 start-9`, three on `span-2`. A header row on
`--g-main` with each option's name, price and a button (`.btn--primary` only for the recommended).
Group headings in `.t-label`; 48px rows, each closed by a 1px rule; a check with an `.sr-only`
"Included", a grey dash ("Not included") or a short value. Keep this table in flow.

**At 390.** Each option as its own block of rows; never sideways scroll.

**Mistakes.** Sideways scroll on the phone; columns off the grid.

### faq

[Worked example](../assets/own/run-questions.html)

**Job and use.** Answer the buyer's questions about price, terms or use. Put a short set with the subject that raised the questions.

**At 1440.** The page's split: on the left the h2 "Questions", a grey line and a `.link` to
`#contact` (a `mailto:` or `tel:` only with an address or number the brief gives); on the right
one `.faq__item` per question with an h3, answer and closing rule. Keep answers open for this recipe. For a folding FAQ see `system.md`.

**At 390.** One column.

**Copy.** Questions in the buyer's words, at most 60 characters; answers under 50 words, starting
with the answer. Example, Ferrow: "Can I cancel at any time?" "Yes. Cancel in Settings and you are
not billed again."

**Mistakes.** Questions written for the seller or answers that evade the question.

## Closes

The close is the last section of main. Put its dealt band on the section and align the heading with the band’s text zone. Repeat the main action when it belongs here.

### close-type

**Job and use.** A final reason to act. Omit a repeated action when the same decision is directly above.

**At both widths.** Set the action immediately under its offer, at the width of its label. Put eligibility, price or other conditions in body-size `.terms` beside it.

**Copy.** Example, Rotaro: "Plan next week's rota in ten minutes" / "Start free trial" / "Free for
14 days. No card needed."

**Mistakes.** A second button; the big button anywhere else on the page; a ground behind it; a small chip, card or window floating beside the headline (r23: a trace chip beside the close's headline): a close is words and the one action, or one picture in the grid where the dealt close has a picture slot, and the callback to the hero is said in the headline.

### close-photo

**Job and use.** The close for a place, a product or a service: the main action beside a photograph
of the place or the product in use. One of the closes `start.mjs deal` deals.

**At 1440.** `.closing__cta.close--photo`: a head row (the h2 of at most eight words, one line such
as "Open today 7:30 to 16:00", the main action), then the client's photograph down to the links,
from line to line. Keep the action and text clear of the subject. A place can use a square crop on five columns with the words beside it.

**At 390.** The words and the full-width button, then the photograph.

**Copy.** Example, Fenn: "Book a Saturday wheel class"; "Three hours, €65, clay and firing
included."; "Book a class".

**Mistakes.** Repeating the hero crop or losing the action against the picture.

### close-word

**Job and use.** The h2 and the button, then the client's name set across the `.wrap` in the display
face only when the quiet plan also deals a large wordmark. Otherwise show the heading and action alone.

**At 1440.** `.closing__cta.close--word`: the h2 and the button on one head row, then the name as
one line. The shared script fits its font size to the real name and font. Very long names wrap.

**At 390.** The head stacked; the name across 342.

**Mistakes.** The name larger than the page can hold at 1024; the name repeated in a footer
wordmark.

### close-split

**Job and use.** Any kind with a photograph left to show: the main action on a tinted panel with
the facts that decide it, beside a photograph.

```html
<div class="closing__cta close--split">          <!-- data-side="end": the panel on the right -->
  <div class="close__panel">
    <h2 id="close-h">Order a cake</h2>
    <p class="t-lead">Two days' notice, collected from the counter.</p>
    <dl class="close__facts"><div><dt>Notice</dt><dd>2 days</dd></div><div><dt>From</dt><dd>£28</dd></div><div><dt>Reply</dt><dd>Same day</dd></div></dl>
    <a class="btn btn--primary" href="#order">Order a cake</a>
  </div>
  <div class="close__media"><img src=".." alt=".." loading="lazy"></div>
</div>
```

**At 1440.** The panel on span-6 (the tinted ground, 48px inside, the button at its foot), the
photograph on the other six, both down to the links. **At 390.** The panel, then the photograph
(200px at least), the facts one under another.

**Mistakes.** Facts the brief does not give; the hero's photograph; a fourth fact.

### close-form

**Job and use.** The full booking form at the close. A hero booking bar carries its choices here. For an on-page shop put the order pad within the first three sections and keep delivery and returns at the close.

```html
<div class="closing__cta close--form">
  <div class="section-head"><h2 id="close-h">Book a room</h2><p>We reply within a day.</p></div>
  <form class="form close__form" ..> the booking-form fields (starter.html; booking-form in `sections-library-content-types.md`) </form>
</div>
```

**At 1440.** The head on five columns (the h2 up to 88px), the form on the tinted ground on the
right six, as tall as the row; the links row starts 128px under the form. **At 390.** The head,
then the form full width, then the links.

**Mistakes.** Asking for the same details twice or dropping a date chosen on the hero.

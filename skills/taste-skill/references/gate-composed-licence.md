# Gate: the composed licence in full

Open this file when a finding names a composed section, when you need to know whether a check judges a scene, or when `composed-unnamed` fires. The rule itself is in `gate.md`.

## What counts as composed

- A section marked `data-scene` with any role but `practical`.
- The section that holds the big piece (`data-big`) or the signature (`data-signature`).
- An architecture's track (`data-ar-track`, all its sections).
- A kit scene's stage (`data-big-scene`).

The licence finds what is inside by the marks alone: by the ids inside, and by the short path a finding names its element with, so an inner part needs no id. `composed-unnamed` warns when the section itself has no id and no first class of its own.

An architecture's track needs no `data-scene`: it holds its screens by itself (no `blank-screen` for its pinned screens), its own sideways row is no clipped carousel, and its steps are not read as a common card row. A track that is no section (`main > div[data-ar-track]`, the day-journey) is transparent: its child sections are the page's sections, one h2 each.

A `data-scene` whose value is one of the seven roles (`bleed`, `display`, `object`, `screen`, `split`, `quiet`, `practical`) is a section's role; any other value is the objects kit's mount, read as an effect.

## Not judged in a composed section

These checks read composition, so the gate does not judge them there:

`container-edges`, `row-lines`, `section-height`, `section-air`, `empty-area`, `empty-band`, `one-section`, `split-pair`, `hero-screen`, `hero-fold`, `edge-left`, `edge-right`, `bleed-one-side`, `spill`, `lines`, `one-sided`, `uneven-columns`, `thin-section`, `split-run`, `boxed-run`, `stagger`, `top-stagger`, `off-grid`, `col-edge`, `right-edge`, `centre-axis`, `row-gap`, `section-gaps`, `hole`, `proximity`, `heading-scale`, `heading-align`, `split-align`, `tilt`, `no-visual`, `text-only`, `card-visual`, `card-layout`, `half-empty`, `view-thin`, `picture-sparse`, `small-in-frame`, `headline-narrow`, `no-scale-contrast`, `photo-tall`, `hero-empty-column`, `flush`, `cramped` (padding, heading gap, card gap).

`words-beside-picture` leaves the section out of its count, except a `split` scene, which still counts.

A composed hero answers `hero-match` only when the plan dealt a picture and the hero shows none. A skip link parked off the screen until the first Tab is read by no edge or overflow check. A page whose sections are mostly scenes may draw its lines without a `.wrap`. What these checks would have said is kept in `gate.json` under `found.licensed`.

## Judged everywhere

Breakage, the house rules and the slop list are judged in composed sections too:

- Overflow at 320 px and on every width, `collide`, `cut-text`, `overlap-text`.
- `contrast` and `busy-ground` for text over a picture.
- Broken, missing, stretched or upscaled pictures.
- Console errors, `perf`, reduced motion, no-script visibility, `tap-size`, focus.
- `heading-lines`, the word budgets, `picture-mix`, `hairline-heavy`, `mockup-glow` and the other mockup rules.
- The copy and motion lints, and every other check not listed above.

## Detail Files

- `references/gate.md` — running the gate, the checks a builder plans for, the polish step and finishing a round. Open it with `muse.read` first on any gate work.
- `references/gate-checks-layout-motion.md` — exact thresholds for the deal, hero, layout, motion and finish checks. Open it with `muse.read` when the gate names one of those checks.
- `references/gate-checks-pictures-screens.md` — exact thresholds for pictures, phone, held stages, the screens block and the slips block. Open it with `muse.read` when the gate names one of those checks.

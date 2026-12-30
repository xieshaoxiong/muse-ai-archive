# Working commands

Run in the film project. Substitute the absolute `scripts` path for `<S>`; quote paths with spaces. Python 3.10+, FFmpeg with libx264 and ffprobe suffice for the audio index, grids and review; NumPy is needed for measured timing and the optional renderer/mixer. Use a project environment; nothing is installed in the skill. For a brisk film start with [effects and pace tools](effects.md); NumPy+OpenCV serve the compositor/previews, pace check uses NumPy/FFmpeg/ffprobe.

Worked code and caveats are in the detail files at the end. Jump to [frames](tools.md#read-every-other-frame), [listening](tools.md#listen-against-one-picture), [camera](tools.md#keep-the-camera-and-event-in-agreement), [lettering](tools.md#keep-type-sharp-through-a-camera-move), [rendering](tools.md#render-and-mix), [script](tools.md#read-the-script-on-its-own), [transitions](tools.md#choreograph-a-line-and-a-change-of-shape), [comparison](tools.md#compare-two-moments).

## Find a score and the right take

Start with cleared or original files. `suggest` searches [70 music selections by 18 artists/ensembles and 57 sound sources](catalog.json) offline, each with an editing idea and source page. Listen to at least two musically different contenders over the same shot (rests, attacks, ending); confirm the individual recording's terms and keep the original plus permission record in the project.

Compare 2–8 local recordings with `st.audition([("audio/a.wav", 9.5), ("audio/b.wav", 24.0)], "work/compare.wav", seconds=8)`: starts in seconds, main accent on the same frame. The private 48 kHz stereo WAV holds equal excerpts 0.5 s apart, constant gain, edge fades, one loudness target (dropped for all if one needs headroom); it returns `at_s`, levels and gains. Remove it from shared packages.

`--match` requires all terms; `--prefer` ranks by desired-tag fit; `--shortlist` leads with the best match, then tag fit, artist and instrumentation variety. `--used <credit sheet>` (once per UTF-8 sheet/library) skips linked source pages without following links — shared pages can over-exclude, mirrored/linkless credits can miss. `--avoid` takes full titles/artists. Verify selections and credits side by side. For CC BY give title, artist, original and license links, and describe the edit. Source-specific rules (Loyalty Freak, BigSoundBank, Buckley, MacLeod, Musopen, Freesound): [tools-sound.md](tools-sound.md#find-a-score-and-the-right-take).

```text
python <S>/sound.py suggest music --prefer "live chamber expressive counterpoint" --shortlist 4
python <S>/sound.py suggest fx --prefer "bristle grain wet" --shortlist 3
python <S>/sound.py suggest music --prefer "plucked mechanical" --used earlier/credits.md --shortlist 3
python <S>/rhythm.py audio/score.mp3 --bpm 117 --out score
python <S>/sound.py add music theme --file audio/score.mp3 --credit "Track and artist" --terms "License and link" --source "https://example.org/track" --bpm 117 --zero .08 --tags "pulse"
python <S>/sound.py add fx latch --file audio/latch.wav --credit "Recording and creator" --terms "Recorded for this film" --hit 96 --tags "metal click"
python <S>/sound.py grid music theme --fps 60 --start .08 --seconds 40
python <S>/sound.py verify music
python <S>/sound.py credits music theme --edits "Excerpt edited to picture, faded and mixed with sound effects."
```

Index `audio/library.json` keeps existing entries; omit tempo/beat for free timing; `--zero` is seconds, `--hit` milliseconds; `--library` picks another index. `credits` rechecks SHA-256 and prints only public credit, source, terms and edits — no private details or signed URLs, only takes in the cut.

`rhythm.py`: `--start`/`--zero` are **source seconds**, `--seconds` limits analysis; omit `--bpm` for tempo candidates. `map.svg`/`timing.csv` separate source from edit time. A strong competing phase often means an offbeat; count half/double-time; never force a free performance onto a bad pulse. For effects the first attack, head silence and largest peak can all differ (tick ~11 ms vs latch ~96 ms): pick the one matching picture, keep convincing lead-in; negative placement trims the head. Reported times are candidates.

## Drive a small motion with a recording

Start from a stem; use [a single load and damped response](type-and-vfx.md#let-a-sound-move-one-part) for secondary motion. `rhythm.pressure(samples, (low, high))` maps band RMS −50…−20 dBFS (defaults) to 0–1 — a band measure, not room SPL. Set `start` to the first sample's edit time; `.at()` takes single times or arrays. Hann `window_ms=30` delays ~half its width. Primary contact uses the actual onset; the response (`attack_ms=4`, `release_ms=55`) models material after the strike. `.flex(hz=6.5, damping=.62)` solves a driven oscillator at 400/s; damping <1 rings, =1 is critical, output signed/overshooting. Keep natural frequency well below half the film rate. Detail: [tools-sound.md](tools-sound.md#drive-a-small-motion-with-a-recording).

## Listen against one picture

Quick shortlist: `st.audition`. Complete mixes: `listen.py` (NumPy, FFmpeg `ebur128`, local only); open the output `index.html`; `guide.json` holds measurements and names.

```text
python <S>/listen.py master.mp4 --cues points.json --out work/guide
python <S>/listen.py mixes/piano.wav mixes/strings.wav --compare --picture cut.mp4 --cues points.json --out work/choices
python <S>/listen.py mixes/final.wav --compare --speaker --fps 60 --out work/translation
```

Guides link originals in place (same drive). `--compare`: up to 8 aligned inputs; `--picture`: one H.264 constant-rate cut from zero. Comparison copies stay private. Use aligned 48 kHz WAVs (0.4–300 s; `--fps` default 60). One constant gain per take toward `--target` −18 LUFS (lowered for headroom); normalization is audition-only — switch by ear, **Reveal recording** for original level/gain. `--speaker` adds a 280 Hz–6.4 kHz mono check; it cannot simulate a phone. `--cues`: `[{"frame":149,"action":"...","before":1.2,"after":2.4}]`, zero-based, defaults 1.4/2.4 s, frames within the shortest item. `--effects`: one full-length stereo stem per film from zero at mix gain; **S** toggles Full mix/Effects only. Controls, waveform and mono readings: [tools-sound.md](tools-sound.md#listen-against-one-picture).

## Keep the camera and event in agreement

Helpers use pixels/radians; each pose maps local→parent. Apply translation, rotation, then scale to the drawing context. Prefer vectors/native camera for drawing. Core: `st.frame(12, bpm=117, fps=60)`, `travel`, `zoom`, `arc`, `Pose.focus`. Anchor carried items with `world.point`/`world.child`; `moved.inverse().child(handle)` preserves world pose. `Pose.match(a,b,c,d)` maps a local segment to a screen segment; `track` passes through timed points (inspect overshoot); `Pose.fit` least-squares-fits corresponding points — check motion at the exchange, since matched position can hide an abrupt stop. `st.handoff(out, in, cut)` reports `max_px`/`max_velocity_change`; for 3D feed projected points from each real camera at the same instant. Worked code: [tools-camera-type.md](tools-camera-type.md#keep-the-camera-and-event-in-agreement).

### Space moving silhouettes

Project outlines through the current camera; measure visible edges in pixels (no padding/shadows); keep subject order even if paths cross. `st.row_offsets(edges, gap, limits=...)` returns screen-pixel translations minimizing squared shifts; `center=...` packs exact equal gaps. Blend free/packed with `travel`/`mix`, recomputing from fresh projections each sample. Impossible fit raises `ValueError`: recompose or stage fewer. Detail: [tools-camera-type.md](tools-camera-type.md#space-moving-silhouettes).

## Keep type sharp through a camera move

`lettering.py` needs `skia-python`+`uharfbuzz`; use a local sans with real weight/coverage, shape each run as a unit, place outlines in the surface's transform. Multi-script/bidi/fallback/color fonts need a full layout engine. Before storyboarding:

```sh
python <S>/lettering.py --specimen type.png --text "Hi 04:25 AV gq" fonts/Regular.ttf fonts/UI.ttf
```

Blue = sans signal, orange = inspect; x faces are omitted and `shape` raises. Metadata can lie: inspect capitals, punctuation, "1", code/UI substitutions; repeat with real copy; record family/file/license/axes/decision.

`caption(file, text, size=62, y=.55)` centers ink, enforces one line and 10%/9% margins (`size` at 1080 px short edge; `y` fraction of height). `font_report(file).axes` gives variable ranges; bad tags/values fail early. For native text use product metrics: `placed.select("word")`/`clusters` preserve spacing; `line.width` includes advances, `placed.ink` is true curves. Verify tabular digits by eye; an illegible long label needs a better shot, not a shrunken UI. Check the moving camera too (bounds inside frame, `samples=exposures`, `cut=True` at cuts): at 125 px/frame, .36 shutter, 6 samples space stems 7.5 px, 23 under 2 px. Code: [tools-camera-type.md](tools-camera-type.md#keep-type-sharp-through-a-camera-move).

### Stabilize moving thumbnails

If a shrinking tilted image shimmers, `st.raster_passes(source_size, size, opacity)` returns up to two `(w,h,opacity)` source-over draws summing to the requested opacity. Measure midlines in output pixels, keep sources opaque, cache area-filtered sizes, draw both into identical bounds. Skia example: [tools-camera-type.md](tools-camera-type.md#stabilize-moving-thumbnails).

## Render and mix

`scene(t, frame)` returns RGB uint8 `(1080,1920,3)`; positions from `t` seconds, `frame` for stepped/impact/shot choices (constant across exposure samples). Keep alpha clean, edges anti-aliased, text sharp on holds.

```python
st.render(scene, "picture.mp4", 40, fps=60, cuts=[360, 1590],
          samples=lambda t: 5 if 5.2 < t < 6.7 else 2, threads=4,
          cache="work/parts", chunk=240, inputs=[__file__, "fonts/Regular.ttf"], revision="take 1")
hit = st.Cue("audio/latch.wav", 360, 96, 0, .24, -12, "latch", pan=.12)
st.finish("picture.mp4", "launch.mp4", 40, 60, bed=("audio/score.mp3", .08), cues=[hit],
          ducks=[(360, .16, .08, 5)], log="cues.json")
```

Preview with `start`/`stop` (stop exclusive, absolute times). `st.expose` renders one still; `linear=True` averages in linear light. Recovery: list all inputs, bump `revision` for outside changes, rerun the same command — intact 240-frame parts are reused by SHA-256; omit cache/chunk/inputs/revision together for one continuous encode.

`Cue` = file, zero-based frame, **absolute source hit ms**, trim start/length s, peak dBFS, action; `pan` −1…1, `speed` shifts pitch+duration, `reverse` mirrors alignment, `tail` fades out. Duck = (frame, lead s, recovery s, dB). Same event frame for picture and sound. `hit.contact()`: `rise_ms` (first sample within 20 dB of peak) and `peak_ms` (largest sample), relative to contact, positive = late; a 3 ms release can pulse at 26 ms, so audition `hit.at_peak()`. `music_cut`/`mix_audio`/`finish`/`sync_cues` (85 ms window — listen before shifting): [tools-render-review.md](tools-render-review.md#render-and-mix).

### Follow the picture in stereo

Track one point or a group's visible center in final screen projection; separate paths per group; leave score/ambience alone. `dry.follow(positions, width=1920, reach=.6)` copies the cue with path pan (frames strictly increasing, offscreen clamps); `moving.sound(fps=60)` returns sound+contact. Pass project `fps` to isolated checks; compare mono and quiet. Detail: [tools-render-review.md](tools-render-review.md#follow-the-picture-in-stereo).

## Check color on a short proof

Use representative frames through the final pipeline including muxer; compare dark neutral, pale background, brightest brand color. Limited Rec.709 H.264, one track:

```text
python <S>/review.py proof.mp4 --color-only
```

Writes nothing; separates MP4 color box from AVC header. Expect primaries/transfer/matrix = 1, full-range flag 0; (2,2,1) can hide behind a merged report. For full-range RGB prepared for Rec.709:

```text
-vf "scale=in_range=full:out_color_matrix=bt709:out_range=tv,format=yuv420p,setsar=1,setparams=range=tv:color_primaries=bt709:color_trc=bt709:colorspace=bt709" -color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv
```

Convert linear/HDR/wide-gamut upstream — tagging alone changes no values.

## Review a delivered file

### Read the script on its own

Separate ad language from editor/UI labels. Each beat introducing visible copy gets `line` (actual words), optional `role`, `readable` (first legible frame) and `read_until` (first frame the read fails — actual final change, not curve end). `label` stays the editor's description.

```sh
python <S>/review.py --plan edit.json --seconds 6 --fps 60
```

Prints JSON with no movie/encoder/network. Read only `script` lines in sequence: when is the purpose clear, which gaps demonstrate vs. tell example stories? Overlaps count once in `clear_frames`; no score proves quality. Example: [tools-render-review.md](tools-render-review.md#read-the-script-on-its-own).

### Play the words before there is a movie

`--html --out work/rehearsal` rehearses the map in a browser (space play/pause, arrows step frames, green = clear union). Repeat `--plan`/`--name` to compare treatments; **Add audio** stays local. On a real export (`--launch --edit edit.json --html`) the **Script** tab loops exact clear intervals, **Words only** drops picture, **Frames** shows preceding/first-clear/midpoint/last-clear/following. Sheets use your intervals; they do not judge legibility.

Edit map: `edit.json` starts at 0, frames increase, beats end before the next; `sample` overrides the middle proof frame; `kind` ∈ product/action/result/context/effect/copy/brand; `feature` names a capability. The review counts product/action/result and lists stretches away — it recognizes nothing.

```text
python <S>/review.py launch.mp4 --fps 60 --size 1920x1080 --seconds 40 --max-peak -1 --web --auto --html --cues cues.json --frame 1590 --detail 360 960 540 --width 256 --out proof
```

Keep `proof/index.html` relative to the movie; sign off on decoded strips, not browser seeks. `overview.png`/`strip-*.png`/`report.json`/`delta.csv` carry samples, indices, anomalies and per-frame change+luma vs. mono peak. `--web` checks the H.264/yuv420p/limited-709/square/constant/48 kHz AAC preset; `--strict-cadence`, `--silent`, `--auto` as named. Suggestions ≠ technical failures; recheck the whole mux after repairs. Detail: [tools-render-review.md](tools-render-review.md#review-a-delivered-file).

## Choreograph a line and a change of shape

Start from [the shot method](launch.md). [motion.py](../scripts/motion.py) sets exact screen positions, no built-in style. Worked code: [tools-motion.md](tools-motion.md#choreograph-a-line-and-a-change-of-shape).

### Exchange a word and an image at native scale

Hold the baseline, center by true ink, exchange the middle item on a cut (`motion.exchange` + `motion.row`), draw the real image into the returned rectangle. Test width every frame incl. widest gap; RTL runs go in visual order.

### Let a line of type travel with the material

Shape first, move ink by one pose from the real edge (`Polyline.pose`). Verify with `motion.quad_gap` (0 contact, <0 overlap) across the shutter; open paths reject overrun, loops use `closed=True` + `np.unwrap`.

### Change a printed shape into an opening

Pin contour landmarks by vertex index (1–4; first pair = seam); `motion.contour`+`sweep`. Separate loops per hole. Area alone misses self-intersection — inspect intermediates; covered cut or true solid if it folds.

### Lead with the change in material

Drive coverage from real fields (edge distance, ink order) via `motion.ridge` (fill + endpoint-vanishing front), confined to the subject; `stage.reveal_mask` for hard cellular arrival. `motion.center_mark` once for the final signature.

### Let the tip leave the mark

`motion.imprint` solves first tip contact per sample from the same path as the tool. Bake once; sample `at` at fractional exposure (`develop`/`wet`). Split on lifts; tight crop (~63 MiB cached times at full 1080p, 2 samples/axis).

## Test the opening without a title or a soundtrack

Withhold brief and filename. [study.py](../scripts/study.py): Python 3.10+, NumPy, FFmpeg/ffprobe, one timestamped packet per picture.

```sh
python <S>/study.py launch.mp4 alternate.mp4 --first-look --out work/look
```

`01-open.png`: 16 slots over 6 s (first third if <18 s) — at phone size name product, promise, audience before opening `01-rest.png` (25 slots). Grids show original footage: keep private; confirm concerns at full speed.

## Read every other frame

Stream in presentation order; fresh folder; **sheets private**.

```sh
python <S>/study.py sample.mp4 --every 2 --out work/survey
python <S>/study.py montage.mp4 --every 1 --panel br --span 70 103 --out work/corner
python <S>/study.py sample.mp4 --every 1 --span 135 145 --ink dark --region .42 .44 .64 .55 --out work/word
```

Numbers are zero-based source frames. Log first readable, last quiet, first interruption per line. `--span A B` stops before B; `--panel tl|tr|bl|br|all` keeps per-panel clocks; `-check-` sheets flag possible one-frame changes (still inspect joins). `sequence.json` gives positions and per-frame `motion`. Word measurement: `--region` fractions + `--ink dark|light`; threshold counts any similar brightness — verify silhouettes. Detail: [tools-study.md](tools-study.md#read-every-other-frame).

## Compare two moments

Align one visible event at zero on both clocks:

```sh
python <S>/study.py wide.mp4 narrow.mp4 --pair 75 118 --before .45 --after .75 --out work/entrance
```

Zero-based frames, new folder, same file allowed twice; `--sound` adds private first-track excerpts; `--views br full` for four-up. Press **0** for the shared instant; **D** marks reading areas to compare change inside vs. around words. One movement, ≤6 s. Measurement detail: [tools-study.md](tools-study.md#compare-two-moments).

## Measure a motion reference

Frames stream at ≤352 px, one packet per picture; tracking needs `opencv-python-headless` (else auto mode marks it unavailable). New output path.

```text
python <S>/study.py reference.mp4 launch.mp4 --out work/movement.json
python <S>/review.py launch.mp4 --web --fps 60 --seconds 45 --edit edit.json --launch --html --out work/launch-review
```

`changes` (≤8, ≥0.6 s apart), `scale_runs`, `nearby_reversals` (1.5 s), `final_image`, `quiet_tail_seconds` (>0.1% change) are candidates to inspect at full size, not verdicts. `--launch --edit` adds `carry`/`motion` and `readable`/`read_until` intervals (hold-to-end = total frames). Thresholds: [tools-study.md](tools-study.md#measure-a-motion-reference).

## Detail Files

- `~/workspace/custom-skills/cinetic-studio/references/tools-sound.md` — Search, credits/licensing, `audition`, pressure/flex, `listen.py`. Open with `muse.read` for recordings, timing, audio-driven motion, listening guides.
- `~/workspace/custom-skills/cinetic-studio/references/tools-camera-type.md` — `Pose`/`handoff`/`row_offsets`, specimen/caption/tabular code, shutter sampling, `raster_passes`. Open with `muse.read` for camera moves, silhouettes, type, shimmer.
- `~/workspace/custom-skills/cinetic-studio/references/tools-render-review.md` — Recovery, cue contact/`at_peak`/`music_cut`/`sync_cues`, stereo, color, `review.py`. Open with `muse.read` for rendering, mixing, sync/color checks, reviews.
- `~/workspace/custom-skills/cinetic-studio/references/tools-motion.md` — Worked `motion.py` exchange/travel/contour/ridge/imprint code. Open with `muse.read` for type or shape choreography.
- `~/workspace/custom-skills/cinetic-studio/references/tools-study.md` — `study.py` first-look, sheets, ink, pair comparison, measurement. Open with `muse.read` for frame study or motion measurement.

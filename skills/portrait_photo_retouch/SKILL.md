# Supplied Image Edit

## Anchor every edit to the right base image

- Identify the base image before each edit. Use the supplied original photo as the canvas for a first edit, and treat a generated result as the canvas only when the user asks to adjust that result.

- Restart from the original photo whenever the user asks to redo the work or replies to the original asking for a fresh pass. Do not resume an edited snapshot for a redo, because stacked edits carry earlier mistakes into the new result.

- Continue an earlier result with its snapshot only for a small adjustment to that result. Add only newly introduced reference images on a resumed edit.

- Pass a reference image when the user asks for the same item from an earlier image, such as the same hat. Draw only that named item from the reference and keep every other element anchored to the current base image.

- Reset the base when the user supplies a new original photo. Carry over only the elements the user explicitly names from earlier work.

## Carry the accumulated specification

- Keep a running specification for the image across turns, covering expression, teeth visibility, pose and hands, garment style, background, named accessories, finish, dimensions and element sizes and positions. Update the specification with each user correction, keep every accepted setting until the user reverses it, and change only the attribute the user named on the next attempt so a fix for one setting does not undo the others.

- For a generative edit, pass the user's current request verbatim to `media.generate_image`. Add a Context block only when the request depends on the accumulated specification or an earlier reference, and list the carried settings there as plain facts the tool cannot see from memory.

- Restate the invariants the user has set before editing, whether generating or processing, such as unchanged facial expression, unchanged light and shadow structure, and no text anywhere.

## Apply micro adjustments literally

- Treat expression wording as a scale. Showing teeth, no teeth, restrained, slight and kind are different settings, and a request to reduce a smile a little means a visible but modest reduction from the current result. Never enlarge a smile the user has asked to soften.

- Treat a garment change as a change of style and cut, not only of color. Change the silhouette, length, hem, hood, fabric cues and branding as the request requires, and remove logos when the user asks for a clean garment.

- Treat background wording as scene requirements, including indoor or outdoor placement, venue character and openness of the space. Enforce a no text request across the whole frame, covering signage, posters, clothing text and watermarks.

- Treat a realism request as a finish requirement. Reduce sharpening, clarity and contrast that make skin and edges look artificial, keep natural skin texture, and favor the look of a real photograph over a polished render.

## Handle geometric edits to any supplied image

- The anchoring and specification rules above apply to non portrait images such as posters and graphics as well.

- Prefer deterministic image processing over generative redraw when the request is geometric, such as cropping to a stated aspect ratio, resizing or repositioning an element, or leaving a stated gap. Generative redraw can alter text and fine detail the user asked to keep, while a measured crop and resize leaves untouched regions pixel identical.

- Work out the geometry before editing. Compute the target dimensions from the stated ratio and crop direction, scale a preserved element so it fits fully inside the new frame, and place it with the gap the user asked for between it and neighboring content. When the user replies to a delivered version asking for a further size change, adjust from that version by the named amount only.

- State the measured output dimensions on delivery, after the inspection checks below pass.

## Inspect before delivering

- Open the result with `muse.read` and compare it against the base image and the running specification before delivering. For a portrait, check face identity, expression and teeth, light and shadow structure, garment style and hem, logos and background text, hands, and overall sharpness. For a geometric edit, confirm the output dimensions match the stated ratio, the preserved element is complete and inside the frame, the requested gap is visible, and text and other invariant regions are unchanged.

- Name the specific changes inspection confirms when you deliver, such as the smile setting, the garment cut, the background, or the measured dimensions and element gap. Do not claim a change succeeded when inspection shows the smile is still too large, the garment only changed color, text remains, sharpening still looks artificial, dimensions miss the stated ratio, a preserved element is clipped, or a requested gap is absent.

- Present the result with any mismatch stated plainly and let the user's next correction drive the next attempt. Do not silently regenerate to improve a result the user has not asked to redo, and do not treat a delivered version as final until the user confirms it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer two expression or garment variants side by side when the user is calibrating taste words such as trendy or slight, so one choice settles the setting instead of several single attempts.

- Ask for a clearer original photo when face detail, hands or garment edges are too small or blurred to judge, since inspection cannot confirm what the source does not show.

## Detail files

- `~/workspace/custom-skills/portrait_photo_retouch/skill.yaml` holds the descriptor, evidence handles, measurement criterion and review dates. Open it with `muse.read` when auditing why this skill exists or when it is due for review.

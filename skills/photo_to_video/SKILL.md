# Photo and Video Generation and Editing

## Anchor to the named source clip

- Identify the target asset before generating. Name it by origin and duration, such as the original supplied clip, a generated continuation, or a stitched composite, and keep that asset fixed through the edit.

- Anchor a new edit to the asset the user's latest message references. When the user replies to the original request or names the original clip, edit that original clip rather than the latest derivative, unless they name the derivative.

- List the deliverables in your working plan before generating, such as an edited original, a standalone continuation, or a stitched full version. Restate the revised list in one line when the user changes scope.

- Treat a statement that a part is not needed as removing that part entirely. Drop the named segment and every composite that contains it, and do not reinterpret the narrowing as only dropping its standalone delivery while keeping a stitched version built from it.

- Stop or cancel work on a removed part and its derivatives when scope narrows mid task. Generate only the remaining target, and confirm the narrowed deliverable set before delivering anything built from the removed part.

## Confirm the request and its limits first

- Read the supplied photo or video and the request together and note how many people appear, what motion or edit is wanted and what duration is wanted.

- Check the current duration limit of the generation route you will use before you generate, and check it against the current generation model version. Duration caps are version bound. An earlier model capped one segment at about 10 seconds and a model released on 2026-12-16 raised the single segment range to 4 to 30 seconds, so never quote a cap measured or announced under a replaced model version.

- Confirm the limit from the route you will actually run, such as the tool's current behavior or the current model release notes. When the current limit cannot be confirmed before generating, say so and offer the segmented route as the fallback instead of promising a single segment length.

- Tell the user before generating when the requested duration exceeds what one segment can deliver. Offer a real alternative in the same message, such as generating consecutive segments and stitching them, continuing from the last frame, or delivering the longest single segment.

- Proceed with the option the user picks. When the user has already made the choice clear, proceed without asking again.

## Edit an existing video without widening the change

- State what will change and what will stay before generating a face or person replacement. Keep the replaced person's body, clothing, position, action and timing, every other person, the scene, the camera and the original audio unless the user asks to change them.

- Carry the replacement identity from the reference photo into the face, and make the new face follow the original performance, including expression, lip movement and head turns, so the edit reads as the same take with a different person.

- Preserve the original audio track for an edit only request when the route allows it. Say plainly when generation replaces the audio instead of preserving it.

## Generate with identity preserved

- For a photo to video generation, carry face and appearance preservation into the prompt explicitly for every person in the source photo. State that each face stays unchanged and consistent with the source photo throughout the video. A person replacement in an existing video follows the replacement rules above instead, with the reference photo as the new identity.

- Keep the requested motion compatible with that constraint. Prefer motion that keeps faces visible and avoid asking for turns, occlusions or crowd movement that invite face swapping or merging when identity matters most.

- Generate with `media.generate_video` when it fits the request, or use a connected video connector found through `muse.connector_search` when it better meets the duration or quality need. Check connection state through the connector doc before depending on it.

- For a multi segment result, generate each segment from the same source photo or from the previous segment's end frame and keep the identity wording identical across segments so appearance does not drift between cuts.

## Check and deliver

- Inspect the result before delivering when you can view it. Confirm the duration matches what you promised, each preserved face still matches its source, and a replaced face matches the reference photo while following the original performance. For an edit of an existing clip, confirm the delivered duration matches the target clip, not a continuation length from an earlier plan.

- Regenerate once with a stronger identity constraint or gentler motion when a face has clearly drifted. Report honestly when drift remains instead of claiming the face is unchanged.

- Disclose every incidental change generation made beside the requested edit, such as burned in watermarks or subtitles removed, audio replaced, or framing shifted. Never hide an incidental change inside a claim that everything else stayed unchanged.

- Deliver crisply in the user's language with the actual duration stated. Never disclose a duration shortfall for the first time after delivery when it was knowable before generating.

## Recover from a failed generation

- Retry a failed generation once with a simpler motion prompt, keeping the target duration for an edit of an existing clip. Shorten the duration only when a shorter deliverable still meets the request or the user accepts it.

- Stop after that retry and tell the user what failed and what alternative route you can try next. Do not loop through repeated identical attempts.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a longer request into consecutive segments and stitch them when one segment cannot reach the requested duration.

- Reduce motion intensity or keep the camera steadier when face consistency matters more than energetic movement.

- Ask for a clearer or higher resolution source photo when faces are small, blurred or partly hidden, since identity preservation depends on what the source shows.

## Detail files

- `~/workspace/custom-skills/photo_to_video/skill.yaml` holds the descriptor, evidence handles, measurement criterion and review dates. Open it with `muse.read` when auditing why this skill exists or when it is due for review.

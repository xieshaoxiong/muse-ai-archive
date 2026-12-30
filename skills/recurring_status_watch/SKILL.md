# Recurring Status Watch

## Start a watch from the recorded pattern

- Treat a bare identifier from the user, such as a tracking number, as a request to start a watch only when the recorded pattern for that kind of item is that bare identifiers start watches. Report the current state at once, then start the recurring check with the recorded cadence, channels and closing condition. Without that recorded pattern, report the current state and offer the watch instead of starting one.

- Inherit the latest recorded notification format whole when a new watch starts. Copy the field order, line breaks, title styling, icon and spacing, place name form and estimate wording from the most recent confirmed example instead of rederiving any of them for the new item.

- Separate format from instance data in every example the user gives. Values inside the example, such as the origin and destination cities, belong to that item alone. Fill the same slots from the new item's own record and say so when they differ from the example.

- Leave unknown slots marked unknown or out, as the recorded format allows. A route line needs a confirmed origin and destination, and a current transit hub is neither. When the destination is not yet in the record, name the origin and the latest node without presenting the hub as where the item is going.

## Estimate arrival in the recorded vocabulary

- Use the provider estimate when the record carries one, converted into the recorded wording. When the field is empty, estimate from the latest event stage and mark the value as an estimate in the recorded form.

- Pick one most likely day or date in the vocabulary the user confirmed, such as today, tomorrow, the day after or a named date. Never widen it into a range or a hedged variant the user has replaced, and never invent a precise time the record does not support.

- Base the stage estimate on where the item stands, such as out for delivery, at the destination city hub, in transit toward it or newly collected. State the basis only when the user asks or the estimate changes against the previous report.

## Propagate every format change to all watches

- Apply a format change to every active watch of that kind and every channel variant in the same turn. Read back each job definition after editing and confirm the change from what the definitions now say, naming which watches and channels were updated.

- Put the exact spacing, icon placement and punctuation inside the literal template string in each job definition, not only in prose describing it. A template that omits a space the prose requires will reproduce the omission on the next run.

- Show the user one rendered example in the new format with real current values, plus the plain text channel variant when it differs. The example is the proof, and a claim that jobs were synced without it asks the user to trust the edit.

## Handle provider lag and closure

- Cross check a second source when the primary provider shows no record or no new event for an item the user just handed over. Report from the source that has the event and name which source supplied it.

- Seed the watch baseline from the newest event across sources, with its time. Later checks push only events newer than that baseline, so a lagging provider catching up never replays events already reported.

- Keep checking on the recorded cadence while the primary provider lags, and stay silent on no change rounds when that is the recorded rule. Surface a coverage gap only when the lag means new events would be missed, with the added check cost stated before any extra polling starts.

- Close the watch on the terminal event. Send the final report in the recorded format with the terminal time in place of the estimate, then stop the recurring check and close the tracked item in the same turn.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep one shared format example in memory and point every watch definition at its wording, so a change edits one place and each job copies from it.

- Add a low frequency second source check at the hours events usually land when the primary provider lags by hours, priced against its free quota before it starts.

- Batch several identifiers handed over together into one setup pass that reports each current state, then starts each watch with the same inherited format.

## Detail files

Open each with `muse.read` at the moment its entry names.

- `~/workspace/custom-skills/recurring_status_watch/skill.yaml` holds the descriptor, evidence handles, measurement criterion and review dates. Open it when auditing why this skill exists or when review is due.

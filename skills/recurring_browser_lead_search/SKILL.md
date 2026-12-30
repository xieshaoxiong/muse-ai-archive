# Recurring Browser Search

## Set up the round from the recorded criteria

- Read the recorded criteria and job definition before searching, and treat them as the source of truth for keywords, places, freshness, cadence, push format and delivery. Keep personal criteria in memory and the job definition, updating them when the user changes a rule.

- Restate the first and last run when a schedule boundary is ambiguous, and name the effective round before applying it.

- Check current time in the user's timezone against the active window before searching. When a round fires early, wait until the window opens. Treat a round that started outside its window and skipped searching as not run, never as completed with no new matches.

- Read the seen-items file and previous log before searching, to dedupe and rotate toward combinations the last round did not cover.

- Diagnose the cause when the user sends a missed item, and say whether search never surfaced it or a filter excluded it. Reconstruct every round since publication from logs, naming combinations that ran for its place and whether it ever entered a list, then propose the rule change that closes the gap instead of only pushing the item.

- Surface any inclusion category the criteria do not decide instead of silently excluding it. Show a concrete example, ask for the decision, record it with its effective round, push included categories with the user's label wording, and never apply an unapproved exclusion.

- Retire a source completely when the user says to stop. Remove or disable its rounds, keep its seen-items file and logs, confirm the stop, and do not revive it or keep reporting its blocks unless the user asks to restore it.

- Honor a recorded browser environment or egress constraint by the detail in `~/workspace/custom-skills/recurring_browser_lead_search/environment-verification.md`. Open it with `muse.read` before setting, verifying or removing an environment constraint. Core rules are metadata over proxy inference, capped reopens, and scheduler proved launch routing.

- Record parameters per platform, never copied across platforms. Carry over only user named elements, such as push format and dedupe, and set warmup, challenge handling, explanation mode, favorite reporting and backfill exceptions from that platform's own instructions. Do not invent extra steps such as a backfilled favorite or a per round favorite count.

## Search slowly in the live browser

- Search by slow, human paced browsing in the logged-in browser when the account is risk sensitive or the user rejected script automation. Explain the risk tradeoff before proposing automation, and follow the user's decision.

- Meet the coverage minimum every round, counting distinct place and keyword combinations and places. Do not end a round after a few minutes and call it complete. When a browser task aborts mid round, reconcile partial work from the log before restarting, so done work is not repeated blindly.

- Reserve part of every round for generic combinations in the recorded wording, and build vocabulary, sort order handling and keyword length tests by the detail in `~/workspace/custom-skills/recurring_browser_lead_search/search-vocabulary-and-sort.md`. Open it with `muse.read` before setting combinations or opening triggers, diagnosing a missed item, or proposing a vocabulary change. Core rules are default sort candidates opened before any filter switch, recall and opening layers kept apart, demand side phrasing, and keyword length settled by live test.

- Guarantee topic and generic seeking coverage per place within a bounded number of rounds. Log each place's last activity or topic combination round and last generic combination round, and prioritize places nearing either bound, since rotation alone can leave a place with only one kind of combination for a whole evening.

- Scroll each combination to the recorded depth, record actual depth when the list ends sooner, and never claim coverage the log cannot show. Append pushed item IDs to the seen-items file as soon as they are pushed, so later rounds never push them twice.

- Open each plausibly matching result and read the full body and bottom tags before deciding, since a match can hide in tags and an advertiser can hide behind matching tags. Open every item whose title signals seeking, holds only generic tags, or shows a plain background text thumbnail, and read its image text for place, date, topic and conditions such as invoicing before judging it.

- Confirm every filter from the page before pushing, including place, freshness in the user's window, and whether the poster genuinely seeks the service rather than advertising it, already served, or posting a passed date. Exclude anything whose freshness cannot be confirmed.

- Verify marketplace listings field by field from the detail page. Read model, color and condition from photos and description together, mark condition as seller claimed when only text supports it, write the recorded not stated marker for omitted fields, and dedupe by item ID. Report listings that cannot be opened, need an app scan, or lack usable photos as unverified gaps.

- Confirm which account is active before any account bound action. At an account picker, choose the recorded account and verify the signed in identity before favoriting or saving, and confirm the account a save landed under. Favorites under a different account do not count, so redo them under the right account when the user asks, and update the recorded login scheme when the user changes the account.

- Verify login state before declaring it expired. Refresh and reopen the homepage and check the avatar or signed in marker, and report expiry only when that check still shows signed out. When the user just signed in elsewhere, recheck in that window.

- Warm up the account before searching when the recorded rule calls for it. After the login check, browse the home feed for the recorded duration and item count, read only, then start. When warmup lands on a risk block page, stop and report the round blocked.

- Treat shortening a protective warmup as a controlled test, never a plain cost cut. Record revert triggers before it starts, such as any risk block, security limit, frequent access prompt or forced logout, plus the observation window, progress report point, confounders blocking single cause attribution, and which in flight round uses the prior warmup and which starts the test. When a trigger fires, report it and end the test, then apply the user's live decision on what reverts and what stays. A keep instruction supersedes the predeclared rollback order, so restate current settings and the effective round. Warmup duration and items opened are separate settings.

- Read only unless an interaction policy is recorded. When the user proposes liking, favoriting or following matches, lay out the tiers with risk signal strength, notification visibility, added cost, and any running test they would confound, then apply only the tier the user picks, recorded with its effective round.

- Interact only after a locked pass decision, by the detail in `~/workspace/custom-skills/recurring_browser_lead_search/explanation-and-delivery.md`. Open it with `muse.read` before favoriting. Core rule is every recheck locks the decision before any favorite click.

- Treat a favorite or save as a reversible placeholder. Buying, offering, paying or messaging a seller each need their own explicit instruction. Confirm the saved state on the page before reporting items saved.

## Recover from login and risk blocks

- Stop that round when a security limit, captcha other than a recorded drag slider, rate limit, account exception or risk prompt appears, and report the block promptly. Do not retry repeatedly or search other combinations, and never substitute a no new line for a block needing user action. A drag slider is the one bounded exception when the recorded rule allows attempting it. Interpret a short user instruction to handle the slider as that browser challenge task in context rather than refusing it in the abstract, drag at a human pace up to the recorded attempt limit, and stop and report when attempts run out or it escalates to a scan or phone verification only the user can complete.

- Classify the block from what the page shows before choosing a remedy. A signed in avatar with search jumping to an account exception page, or a first search returning empty with a trouble prompt and no block code, is a search side block, so do not relogin or backfill on top of it, and report combinations left unsearched with the gap start time. A blank page with no code that recovers after an environment change is a soft interruption, so resume and disclose it, not a hard risk trigger unless the recorded rule says so. A security limit page followed by a signed out state is a forced logout, so report it as login loss needing a user login decision.

- Count the account's recent density before blaming the platform. When a block lands after same day logins, searches and favorites across tasks, tally them from logs, say plainly when the user's own density likely triggered it, cool down before any backfill, and run it at a slower pace.

- Stop the round when a logged out search triggers a forced login or security wall, and do not attempt login, work around the wall, or retry in a burst without user direction. Report it incomplete, ask whether to log in or wait, and follow the choice.

- Run a text message code login by the detail in `~/workspace/custom-skills/recurring_browser_lead_search/login-recovery.md`. Open it with `muse.read` before starting a code login or reporting one failed. Core rules are a fresh window, direct code entry, same environment marker confirmation, and page bound reporting.

- Backfill the missed interval once access is restored after login failure or a security block. Recalculate freshness from the backfill time, not original round times, dedupe against the seen-items file, and report which rounds were missed and that the backfill covers them. Run one normal round of volume, usual combinations, depth and pace, never multiplied by missed rounds, and state that volume plainly when the user raises risk concerns.

## Verify before reporting

- Write a per round log with start and end time, combinations searched, places covered, results opened and checked, and exclusion reasons. Keep the log out of the push. Record every combination's screens scrolled, items scanned and items opened beside round totals, since totals cannot prove depth. Record generic tag and text image items opened as their own line beside the broad combination that surfaced them, since a round that opened none cannot claim it checked the image text blind spot.

- Check the log before reporting any outcome, since a succeeded job proves only that it ran. Report no new matches only when the log shows searching inside the window at the coverage minimum. When the log is missing or below minimum, say the round did not complete, then rerun it or ask how to proceed.

- Reconcile worker or scheduler status against the log and the delivered main chat report before acting, by the checklist in `~/workspace/custom-skills/recurring_browser_lead_search/explanation-and-delivery.md`. Its core rule is that a round closes only when its outcome message exists in the main chat.

- Bound a delegated browser search inside the round budget with an internal checkpoint set from recent round durations, well before any scheduler hard timeout. At the checkpoint, check the task status and last activity, and when it has gone silent past the point recent rounds finished, recover any partial results it holds or stop it while time remains to write the log, update dedupe and deliver the outcome. Never wait passively until the hard timeout kills the round with no log, no dedupe update and no mirror send. The checkpoint is internal bookkeeping, and a user facing progress report still follows the recorded materiality rule below rather than firing at every checkpoint.

- Report a long running round unasked. When it runs materially longer than recent rounds or blocks the next, tell the user it is running, how long, when it last showed activity, whether the cause is confirmed, and what happens to the queued round. Offer stop or finish when stopping is an option, and never present an inferred cause as confirmed before the log shows it.

- Bring back one of three outcomes for every expected round. Send full new matches, the explicit no new line in the recorded wording, or a blocked or login report, and never end a round silently. Recover a missing report from the log when a worker searched but never filed one, checking what it already pushed before rerunning, and tell the user the report was delayed.

- Verify pushed items through in-site navigation when direct links fail or redirect. Search the exact title inside the logged in site, confirm the opened address carries the same item ID, and read account identifiers from the author profile when only a display name shows. Two identical redirects end the direct link route, not the verification.

- Log any candidate that cannot be opened with title, author and displayed time, recheck it a bounded number of times by title and author search, and report it as an unverified coverage gap when it still cannot be located. Never count it as a match, exclusion or no new result, and state its place and demand could not be verified.

## Push as the user confirmed

- Push each confirmed match as soon as verified when the user asked for immediate pushes, then finish remaining combinations so later matches are not missed.

- Follow the recorded push format example exactly, including field order, numbering, spacing after the number, blank lines, clean links without tracking parameters, and an explicit not shown marker instead of an invented field. When example and habit disagree, the example wins.

- Treat the message boundary and order as part of the format, by the detail in `~/workspace/custom-skills/recurring_browser_lead_search/explanation-and-delivery.md`. Open it with `muse.read` before composing a push or explanation. Core rules are result first, explanation after, per platform explanation mode, and plain language with shorthand kept in the log.

- Render time fields as the recorded format requires, not as the page displays them. When it asks for clock time only, convert a relative display into the clock time at retrieval, write hour and minute with no date, mark converted times approximate, and never push replaced relative wording.

- Self check the composed message before sending. Confirm it starts with the main title, separators carry exactly the recorded invisible character, numbering sits flush with the recorded bold state, the title link uses the recorded form, no blank line splits title from fields, and fields and wrapped lines run consecutively and flush, including any leading invisible character defeating auto list indent. Apply the same check to the explanation message, since its numbered points indent as a markdown list unless each line carries the recorded flush treatment, and its spacing after the heading and between points is part of the confirmed format.

- Diagnose rendering anomalies and prove format changes by the detail in `~/workspace/custom-skills/recurring_browser_lead_search/rendering-diagnosis.md`. Open it with `muse.read` when a push renders wrong or before changing any format. Core rules are compare sent text against the rendered view before changing anything, never resend an altered format first, and a user confirmed demo before any effective round.

- Send a browser or desktop card only when the user's rule says to attach one, such as with matches or a blocked report, not with a no new line. Use the mode the user confirmed renders on their device, a chat internal browser window whose navigation card is embedded in the push. When the user chooses on demand cards, end those pushes with a single tap card option instead, proved by a test push the user taps.

- Answer a direct card request and verify card rendering by the detail in `~/workspace/custom-skills/recurring_browser_lead_search/card-delivery.md`. Open it with `muse.read` before sending a card. Core rules are no filler text, a live displayable window, and resending from a fresh window when the first card does not show.

- Mirror exactly the outcomes the recorded rule names for the secondary channel, each in its recorded form. When the user changes that scope, update the job definition, verify the change, and name its effective round. Rebuild each message in that channel's plain text format instead of forwarding chat markdown, since the two render differently.

- Supervise a mirrored channel bridge and handle failed or unknown mirrored sends by the detail in `~/workspace/custom-skills/recurring_browser_lead_search/mirror-bridge.md`. Open it with `muse.read` before setting keepalive timing, answering idle polling cost, or handling a failed mirrored send. Core rules are measured credential lifetimes, at most one same identifier retry, and failures surfaced in the main chat.

- Deliver findings and stop when the recorded boundary is retrieval only. Do not draft outreach or contact packs, track contact progress, or send follow up reminders unless the user asks in the instance, and drop a lead without reminders when the user says it is handled.

## Tune depth and cost

- Price rounds, present depth cuts, compact reports and verify changed rounds by the detail in `~/workspace/custom-skills/recurring_browser_lead_search/depth-and-cost.md`. Open it with `muse.read` before proposing any depth change. Core rules are price from usage records, separable cuts, compact narrative only, and verify the first changed round.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Rotate combinations from the log, and add the type that would have surfaced a missed item.

- Lower cadence and raise coverage when matches are rare.

- Review logs for seasonal weighting, present counts, and apply dated changes only after approval.

## Detail files

Open each with `muse.read` at the moment its entry names.

- `~/workspace/custom-skills/recurring_browser_lead_search/skill.yaml` holds the descriptor, evidence handles, measurement criterion and review dates. Open it when auditing why this skill exists or when review is due.

- `~/workspace/custom-skills/recurring_browser_lead_search/search-vocabulary-and-sort.md` holds default sort handling, recall and opening trigger layers, demand side vocabulary and keyword length tests. Open it before setting combinations or opening triggers, diagnosing a missed item, or proposing a vocabulary change.

- `~/workspace/custom-skills/recurring_browser_lead_search/mirror-bridge.md` holds bridge supervision, keepalive timing, and failed or unknown send handling. Open it before setting keepalive timing, answering idle polling cost, or handling a failed send.

- `~/workspace/custom-skills/recurring_browser_lead_search/login-recovery.md` holds code login steps, landing confirmation, and failure reporting limits. Open it before starting a code login or reporting one failed.

- `~/workspace/custom-skills/recurring_browser_lead_search/card-delivery.md` holds card request handling, pending task window binding, and rendering verification. Open it before sending a card.

- `~/workspace/custom-skills/recurring_browser_lead_search/depth-and-cost.md` holds round pricing, separable depth cuts, compact reports and first changed round verification. Open it before proposing any depth change.

- `~/workspace/custom-skills/recurring_browser_lead_search/rendering-diagnosis.md` holds rendered view diagnosis and format change proof. Open it when a push renders wrong or before changing any format.

- `~/workspace/custom-skills/recurring_browser_lead_search/explanation-and-delivery.md` holds the favorite decision lock, explanation order, mode, materiality bar and plain language rules, and the delivery checklist. Open it before favoriting or composing a push.

- `~/workspace/custom-skills/recurring_browser_lead_search/environment-verification.md` holds environment identification, egress classification, reopen caps and launch routing proof. Open it before setting, verifying or removing an environment constraint.

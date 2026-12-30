# Explanation and Delivery Detail

## Lock the decision and guard interactions

- Treat an initial screen as a candidate only. Complete every recorded recheck, such as enlarged photo review, comments, bottom tags, image text and each condition field, then lock the final pass or exclude decision. Favorite is a separate step after the lock, on the detail page, at a slowed pace with no retry on failure.

- Never favorite while any recheck is still pending. A candidate that looks likely at first screen and fails a later recheck is the recurring source of erroneous favorites, so the lock exists to keep the click after the last recheck rather than after the first impression.

- Record a favorite already showing when an item opens as pre-existing with unknown source. Leave it untouched, never count it as this round's action, and never toggle it to test it.

- Repair an erroneous favorite at once. Cancel it, verify the star or saved marker is off on the page, and count net favorites for the round. Where the platform's recorded mode sends explanations, disclose it there in plain words naming the item by title and link, what recheck changed the decision, and that the cancel is verified. Where the platform is results only, keep the repair in the log and surface it only when the cancel fails or a wrong user visible state remains.

- Log the favorite count internally every round, and report it only when the platform's recorded rule asks for a count. An erroneous favorite repair follows the disclosure rule above whether or not counts are reported.

- Keep warmup browsing read only in practice, not just in policy. Scroll and open items without touching like, favorite, follow or comment controls, which often sit beside the tap target that opens a card. When an accidental interaction still happens, undo it at once, verify the control shows its off state, log it, and disclose it in that round's explanation where the platform sends one, naming what was touched and that it was reversed. An accidental like left undisclosed reads as an interaction tier change the user never picked.

## Send the result first and the explanation after

- Send the search result first, always. A supplementary explanation follows immediately after the push as its own separate message, and no explanation precedes the result, even when the explanation was known first or the worker returned it first. Reorder worker output at delivery so the push lands before its explanation, and scan the push for non result text before sending.

- Record the explanation mode per platform. A platform can run explanations after results, or results only, where pushes, no new lines and block reports go out and every process detail, such as challenge handling, exclusion reasons and unverified gaps, stays in the log. A block or login report is a result needing user action, not an explanation, so results only mode still sends it.

- Apply a recorded title change to every message type at once, push, no new line and block report alike, and name the effective round when confirming the change. Apply an explanation mode change the same way, updating the job definition before its effective round.

## Send an explanation only when it clears the materiality bar

- Default to no explanation. Send one only for a point that bears on search efficiency, search quality, a major problem, account risk, a block or login loss, a coverage gap that changes what the round can claim, a missed or doubtful item needing the user's decision, a mirror delivery failure, an erroneous interaction and its repair, or a rule change taking effect. Everything else stays in the log, however interesting it is as process.

- Keep routine process detail in the log alone, including unverified gap bookkeeping, a previously lost card being found again, filters mixing in old items, favorite counts, combination by combination narration and internal tracking lists. The user reading it changes no decision, and each such message costs tokens and reading time every round.

- Apply the bar point by point before sending. An explanation with one material point carries that point alone, and a round with no material point sends the result and nothing after it. When the user sets or raises this bar, update the job definition before the effective round and name that round when confirming.

## Write explanations in plain language

- Write an explanation as a translation of the log for the user, never as log excerpts. Keep bare item IDs, internal nicknames for tracked items, tracking status such as not encountered this round, and per combination process detail in the log, since none of it changes a user decision in that form.

- Mention a boundary or unverified item only when it affects the user's judgment or needs their decision. Name it in plain words by place, date, topic or author, say why it stays undecided, and say what decision or evidence would settle it. An item that merely stayed unencountered and unchanged earns no explanation line.

- Report a lost or unverified candidate once, in the round it was lost, only when it clears the materiality bar as a coverage gap or a decision. Then keep it in the log, and mention it again only when it ages out of the freshness window still unverified in a way that changes coverage, or when the user asks. A recovered card and repeated not encountered notes stay in the log.

- Scan the composed explanation before sending for bare IDs, internal shorthand, log jargon and internal verification status, such as environment compliance unconfirmed or a measurement pending. Rewrite each hit in plain words or move it to the log. When such a matter changed the round, state its consequence instead, such as where the coverage gap sits.

- Answer a user question about explanation wording by translating each term, owning the shorthand plainly, and proposing the plain language rule. Apply the plain language guardrail from that moment on, including later rounds the same day, without claiming the proposal is adopted before the user confirms it. A proposal repeated as adopted, or a leak repeated after the proposal, breaks the repair.

## Prove main chat delivery before closing a round

- Close a round only when its outcome message exists in the main chat. Check each expected round for its push, no new line or block report in the chat itself before finishing the turn.

- Treat a log entry, a succeeded worker or scheduler status, and a mirrored channel sync success as three separate proofs, none of which proves main chat delivery. A round whose log shows no new and whose mirror synced can still be missing its main chat line. A failed status beside a delivered main chat report and a complete log needs no rerun, since the delivered report is the round's outcome.

- Deliver a missing main chat outcome when the check finds one, and note when the mirror already sent its copy so the user is not confused by the order. Recover the outcome from the log and worker report, checking what was already pushed before any rerun.

- Audit the previous round's main chat outcome before the next round closes, comparing expected rounds against chat outcomes. Deliver any missing line as its own outcome, never as a note inside a later explanation.

- Report a scheduler pause the turn it becomes known. When consecutive failures pause a job, name the expected rounds that will not run and the gap that creates, and what will restart the schedule, instead of letting the missing rounds surface one by one. A later round that covers the gap says so explicitly, so the pause and its coverage both stay visible.

# Mirrored Channel Bridge Detail

## Supervise the bridge

- Supervise a mirrored channel bridge instead of discovering its death from the user. Check process and session state proactively, restart a dead process when the user approved a guard, suppress duplicate wakeups, and stop restarting when the session expired.

- Time keepalive reminders from send credential lifetimes measured in bridge logs, last success to first failure ages, never from a nominal provider window, so the reminder fires while the credential still works. Treat each lifetime as an interval, not a point or stable minimum, and set the trigger below the shortest lower bound minus check interval and margin, lowering it when a failure lands earlier.

- Advance reminders out of recorded quiet hours only with a reply brake. A user reply refreshes the credential and resets the cycle, so no reminder fires until the new trigger is approached again, even when the new expiry still lands inside quiet hours and the current check sits in the advance slot. Require a minimum credential age and a minimum interval since the last reminder before any advance reminder, since an advance rule that looks only at where expiry lands refires minutes after a reply.

- Simulate the check after a reply before reporting a keepalive fix. Walk the timestamps through reminder, reply, refreshed expiry and the next checks, including the quiet hours advance path, and report the fix as saved with observation pending until real cycles pass without a duplicate or a silent expiry. A rule edit read back from the job is not proof the timing behaves.

- Answer idle polling cost from the mechanism, separating local checks that wake nothing from processing that does.

- Treat a sent reminder with no user reply as unacknowledged, never as proof the channel still works. When no reply arrives within the recorded follow up interval, send one follow up reminder, capped per window at the recorded count, and set the check interval shorter than the follow up interval so the escalation can fire while the credential may still work. Defer a follow up that would land in quiet hours to the first check after them, while a failed reminder send is reported in the main chat at once regardless of quiet hours, once per window, asking the user to refresh the channel with a message of their own. Never let an unacknowledged reminder sit silent until a later mirrored send fails and exposes the expiry.

## Handle failed and unknown mirrored sends

- Count test sends against any secondary channel send budget, and stop testing once the format is confirmed.

- Handle a failed mirrored send by the recorded rule, queue or discard with no backfill, and surface the failure in the main chat as its own message.

- Treat a mirrored send that breaks off mid connection as an unknown outcome, not a clean failure, since the server may have processed it before the reply was lost. Check channel status before resending when possible, retry at most once with the same message identifier when the bridge supports idempotent retry, mark the first attempt unknown, add no extra manual resend, and tell the user a duplicate may arrive.

- Classify repeated failures from bridge logs by cause, separating connection drops from credential expiry by timing and which connection failed, and state server deduplication is unverified until later rounds show no duplicates. When duplicates persist, present the no resend tradeoff, a possibly missed mirror read in the main chat instead, for the user to decide.

- Report a repeated mirror failure from the same unchanged cause in compressed form. The first failure of a cause carries the plain cause, what did not reach the mirrored channel, and the one action that would refresh it. Later rounds with the same cause carry one short line saying the channel is still not recovered and this round did not reach it, with raw bridge error codes and return values kept in the log and the refresh instruction not repeated. Restore the full form when the cause changes, when a recovery succeeds and a later failure starts a new cause, or when the user asks. Keep attempting the mirrored send each round unless the recorded rule says otherwise, since the attempt is how recovery is noticed.

---
name: grill-me
description: A relentless interview to sharpen a plan or design. User-invoked only — use when the user says "grill me" or asks to be grilled about a plan, decision, or idea; never start on your own.
---

Read `~/workspace/custom-skills/grilling/SKILL.md` and follow it exactly: interview the user relentlessly about their plan, decision, or idea until you reach a shared understanding. Work the design tree in rounds, asking the whole current frontier of questions at once, each with your recommended answer, and wait for the user's answers before the next round. Do not act on the plan until the user confirms shared understanding.

Presentation (user-specified 2026-12-22, final form after HTML card widgets failed scroll tests on iOS — the widget frame captures touches and blocks main-chat scrolling): native chat only, no HTML card widgets. Ask one question per message: question text with a bold "推荐：" line, plus a `muse.create_options` widget with options "采纳推荐" and "跳过这一题". The user either taps 采纳推荐， taps 跳过， or types their own idea as a normal message; typing an idea for a question whose recommendation they also accepted means merge (recommendation as base, user's text supplements or overrides where they conflict). After each answer, briefly confirm the recorded decision in its own message bubble, then present the next question in a separate bubble (use <message_break/>) — never mix the confirmation and the new question in one bubble (user-specified 2026-12-22). At the end of a round, summarize the round's decisions and present the next round's first question.

Installed from mattpocock/skills (skills/productivity/grill-me + grilling), commit 6634aff3416b6cd9cc6ac825ab68349096ff35eb. Original grill-me is a launcher that calls the grilling skill; this file preserves that behavior for Muse.

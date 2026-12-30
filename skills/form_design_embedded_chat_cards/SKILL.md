# Embedded Chat Form Cards

## Test the touch path on the device form factor

- Treat an interactive card embedded in chat as a form whose respondent path runs under the chat client's touch rules. Test it the way the respondent will use it, on a phone sized surface when the respondent answers on a phone, before sending a full set of questions in it.

- Keep text entry stable while typing. A card that re-renders on every keystroke can steal focus and dismiss the keyboard on mobile clients, leaving the field untappable. Hold field state locally, update on blur or submit, and verify a field accepts typing before the form carries real questions.

- Give every save and submit action visible feedback the respondent can see at once. A button that saves silently reads as broken even when the data arrived. Show a saved or submitted state on the control itself, and make submission a single action that notifies the asker, with no extra chat message required from the respondent to say they finished.

- Protect the chat's own scrolling. A card window captures touches across its whole container, so narrowing visible text or indenting content does not free a scroll lane while the container still spans the message width. Size and place the container itself so the respondent can still scroll the conversation, or keep the card short enough that the trap never matters.

- Let free text fields grow with their content. A fixed height box forces inner scrolling and hides earlier lines from the respondent. Auto grow the field so everything typed stays visible at once.

## Fall back to native chat controls when cards fail

- Switch to native chat presentation after repeated card failures instead of iterating card layouts. One question per message, native tap options for bounded choices, and typed replies for free text carry the same form without a window between the respondent and the conversation.

- Separate the confirmation of one answer from the next question. Confirm what was recorded in its own message, then send the next question alone, so new questions never arrive buried under prior content.

- Define merge precedence when a question offers both a recommended answer and a free text field. State before collecting whether selecting the recommendation plus writing text means the recommendation stands with the text as supplement and correction, and which side wins on conflict, then record answers under that rule.

- Accept corrections to earlier answers at any point. When the respondent revises a previous answer mid form, record the revision against that question, restate the corrected position, and re-ask only the current question rather than restarting the form.

- Do not claim a card interaction works from its layout intent. When the respondent reports a field, button or scroll area failing on their device, take their report as the test result, fix the named mechanism, and offer the native fallback in the same reply rather than explaining the design.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Send one pilot question in the chosen format and confirm the respondent can answer it before sending the full set, since a format failure found on question one costs one message instead of a round.

- Keep bounded choices as native options and reserve text fields for answers a fixed list would miss, so most questions need one tap and typing stays the exception.

## Detail files

- `~/workspace/custom-skills/form_design_embedded_chat_cards/skill.yaml` holds the descriptor, evidence handles, measurement criterion and review dates. Open it with `muse.read` when auditing why this skill exists or when it is due for review.

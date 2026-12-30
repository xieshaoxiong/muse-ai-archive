# Platform Favorites Versus Remembered Products

## Route the verb to the right list

- Treat a request to favorite or collect products on the shopping platform where they were found, such as 收藏 after a platform search, as an action in the user's account on that platform. Saving those products only to a Muse list does not complete it, even when the reply names the list honestly.

- Treat a request to remember products, such as 记住, as the Muse saved list the base skill covers. Do not also favorite them in the platform account unless the user asks for that too.

- Follow a recorded preference for what favorite means after platform searches when one exists, and state the destination in the confirmation so the user can see which list changed. When no preference is recorded and the destination is genuinely unclear, ask which list before acting instead of defaulting to the Muse list.

- Favorite only the products the user named, including every item when they say all of a shown set. Searching or comparing products does not by itself authorize favoriting them, ordering them or contacting a seller.

## Do the account action in one session

- Batch every pending account action for that platform into one signed in session when the user asks for them together. Repeated sign ins and direct jumps to product pages can trigger app scan verification, and a session lost between search and favoriting forces the whole sign in again.

- Warn before signing in when the platform is known or recorded to allow only one session, since the browser sign in can sign the user's phone app out and repeated sign ins can trigger verification. When the user still chooses the account route after that warning, carry it out and stop re-proposing the links only route for that task.

- Reach each product in the signed in account and use the platform favorite control there. A product already showing as favorited counts as done for that item, and the report says it was already in that state.

## Verify where the user will look

- Confirm each product shows its favorited state on its own page before reporting it done. Then check the account favorites list when the session still allows it, since that list is where the user will look.

- Report a favorites list that could not be opened as unchecked, separate from the per product confirmations. Never claim the list was verified from detail page states alone.

- Name any product that could not be favorited and the step that blocked it, such as a scan verification only the user can complete. Leave the remaining products and the Muse list state exactly as reported, with no silent substitution of one destination for the other.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Send the product links for the user to favorite in their own app when they prefer not to sign the account in through the browser, and say plainly that nothing has been favorited yet in that case.

- Save the same products to a Muse list as well only when the user asks for both destinations, and confirm each destination separately.

## Detail files

- `~/workspace/custom-skills/remember_products_platform_favorites/skill.yaml` holds the descriptor, evidence handles, measurement criterion and review dates. Open it with `muse.read` when auditing why this amendment exists or when it is due for review.

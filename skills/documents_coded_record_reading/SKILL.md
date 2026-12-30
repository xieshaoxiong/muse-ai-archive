# Read Coded Records Against Their Code Tables

## Look every code up before naming it

- Match each code on a supplied record to its entry in the governing code table before stating what it means. Read the table itself rather than inferring a code from its digits, its neighbors or the item you expect it to belong to.

- Read the neighboring entries that separate lookalike codes, and name them when you report the reading. A code family boundary is exactly where a wrong item gets assigned, so show the entry you matched and the close entry you ruled out.

- Treat a code you cannot find in a table as unread. Say the meaning could not be verified and name the table or authority that would settle it, instead of giving the most plausible meaning.

## Read absence and firsthand detail carefully

- Treat an item missing from a record as missing, not as passed, failed or never attempted. State what the record does not show, and name the official record, replay or issuing body that could settle whether it was scored.

- Weigh the user's firsthand account of the underlying event above a generic rule about how the process usually runs. Restate their detail, say which conclusions it supports or weakens, and keep any point the record cannot decide marked as undecided.

- Separate the recorded outcome from performance the record never scored. Completing later steps after a recorded failure can speak to readiness without changing the official result, and the answer should keep those two statements apart.

- Correct a misread code by naming the table evidence that changed the reading. Say which entry the code actually matches, which entry the earlier reading belonged to, and which conclusions change with the correction.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Check the record's own legend, footnotes and issuing notes before the external table, since a sheet can carry a local code variant that the general table does not match.

- Lay the record entries and the table entries side by side in the answer when several codes interact, so the user can check each match without trusting a summary.

## Detail files

- `~/workspace/custom-skills/documents_coded_record_reading/skill.yaml` holds the descriptor, evidence handles, measurement criterion and review dates. Open it with `muse.read` when auditing why this skill exists or when it is due for review.

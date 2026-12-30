# Guided Device Troubleshooting

## Build a test ladder that separates layers

- Start from the symptom pattern and name the layers it could sit in, such as hardware presence, driver, service, name resolution, transport, system proxy or sandboxed application paths. Choose tests that separate those layers instead of tests that only repeat the symptom.

- Order the steps so each result rules a layer in or out. Pair a low level check that bypasses the suspected layer with the failing path itself, such as a command line fetch beside a browser load, an address load beside a name load, or one application beside another that uses a different network stack.

- State with each step what a pass proves, what a fail proves, and exactly what to report back, such as the command output, the error code text or a screenshot of a named screen. Ask for the error code itself rather than a description of the failure page.

- Read screenshots and reported outputs yourself and restate what they establish before proposing the next step. Treat a screenshot as evidence for the layer it shows, and say plainly when it cannot decide the layer in question.

## Keep a ledger across partial reports

- Keep a running ledger of confirmed facts, excluded layers, open hypotheses and items still awaiting the user's result. Update it with every partial report instead of restarting the diagnosis.

- Chase only the items still open. Never re-ask for a result the user already reported, and when a step is repeated, say why the earlier result does not settle it.

- Carry parallel fault lines separately in the ledger, such as a network line and an audio line, and close each line on its own evidence. A fix on one line proves nothing about the other.

- Summarize the ledger when the user returns after a gap, naming what is settled, what is still pending and which single result would move the diagnosis next.

## Hold hypotheses at their evidence level

- Present a suspected cause as a hypothesis with the test that would confirm it, never as the settled cause before that test runs. Wording that announces a culprit invites the user to stop testing at the wrong layer.

- Exclude a suspect only after checking for its residues. An uninstalled program can leave services, startup entries, drivers, firewall rules and registry values behind, so check running processes, startup items, hidden devices and leftover folders before declaring it excluded.

- Change the stated judgment plainly when a test overturns it. Name the earlier hypothesis, the result that overturned it, and the layer the evidence now points to, without keeping the old claim alive beside the correction.

- Treat combined symptoms as evidence about shared layers. When several applications fail together while a bypassing tool succeeds, name the shared path they use and test that path directly instead of treating each application as its own fault.

## Protect the system while repairing it

- Take a snapshot, backup or export before registry edits, driver removal or network stack resets, and name the rollback route in the same step. Prefer the vendor uninstaller and service controls over deleting driver files by hand.

- Stop and stabilize first when the system crashes during repair. Confirm whether it boots, read the crash code and faulting module from the system log, and check for leftover drivers before continuing the original repair line.

- Offer a working bypass early when one exists, such as an application that uses its own resolution path or a direct installer fetched through the working command line route, and label it a bypass rather than a repair of the underlying layer.

- Recommend a clean reinstall only with the evidence that supports it, such as permission damage across services plus crashes, and pair it with a data backup route. Keep repairing in place when the evidence still points to one repairable layer.

## State the capability boundary plainly

- Say plainly when you cannot operate the user's device directly. Installing a chat client on the device does not give you control of it, and guided steps with reported results are the working route.

- Give exact commands, settings paths and expected outputs the user can run and paste back. Keep each message to the next discriminating steps rather than the whole repair tree at once.

- Close a session with what is repaired, what is bypassed, what remains unrepaired and which pending results would resume each line. Never declare the whole fault fixed from one application's recovery.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for one screenshot that shows several ledger items at once, such as a services list or an adapter summary, when separate reports would take several rounds.

- Compare against a known good configuration, such as a fresh user account or a second application on a different stack, when a test on the faulting path alone cannot separate user configuration from system damage.

- Search the vendor support documentation for the exact error code before proposing registry or driver surgery, and carry the documented meaning of the code into the step that uses it.

## Detail files

- `~/workspace/custom-skills/guided_device_troubleshooting/skill.yaml` holds the descriptor, evidence handles, measurement criterion and review dates. Open it with `muse.read` when auditing why this skill exists or when it is due for review.

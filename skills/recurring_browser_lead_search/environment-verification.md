# Browser Environment Verification Detail

## Identify the environment from the strongest evidence

- Prefer runtime metadata that names the browser environment, such as the browser name in a task report or a window listing, over inference from measured egress. Report metadata as the identification when it exists, and use egress measurement only as corroboration or when no metadata names the environment.

- Retire a verification method that returns no conclusion round after round. Record its failure in the log, name it to the user as retired, and switch to a method that decides, instead of repeating an inconclusive check and reporting unconfirmed every round.

- Classify a measured egress by its class, residential against datacenter or cloud, never by one observed operator or country. An egress pool rotates across operators and countries, so any operator list is examples rather than a membership test. When an operator's class is uncertain, log the address and operator name, follow the recorded uncertain rule, and do not reopen repeatedly on uncertainty alone.

## Verify before stateful steps and cap reopens

- Verify the environment at the start of the round, before login checks, warmup, searches, favorites, and any step that sends a login code or otherwise changes account state. Reopening a window after a code was sent strands that code step and wastes the send.

- Cap environment reopen attempts per round at the recorded number. When the cap is reached without landing on the required environment, stop and report an environment block with the attempts, the measurements, the combinations left unsearched and the gap start time. Never keep reopening in hope of a different landing.

- Keep environment blocks distinct from risk blocks and login loss in every report. An environment block means no search ran and the account was never touched. Where the recorded rule allows it, the main chat may backfill at once on the correct environment without waiting for a user decision, while risk blocks and login loss still stop for the user's direction.

## Prove launch routing changes in the path that uses them

- Treat a launch routing change, such as specifying a browser environment or profile at task start, as unproved until a run launched the same way the rounds launch shows the intended environment. A main chat launch that lands correctly does not prove scheduler launches honor the same specification, since launch paths differ in what they accept.

- Report a job definition readback as saved text, never as working behavior. Say the change is saved with verification pending the first scheduled run, name that run when it verifies, and only then report the change as effective. When a scheduled run contradicts the change, say so plainly, name the measured evidence, and switch to a routing method that path actually supports, such as main chat backfill.

## Honor the constraint exactly as recorded, including its removal

- When the user relaxes or removes an environment constraint, remove measurement, reopening and environment reporting from every job definition in the same change, name the effective round, and search in whichever environment initiates the round. A retired constraint leaves no residue checks behind.

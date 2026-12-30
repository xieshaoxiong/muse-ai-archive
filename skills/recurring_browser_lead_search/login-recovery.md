# Text Message Code Login Detail

## Run the code login in a fresh window

- Start a fresh browser task or window for a text message code login instead of reusing a stale window whose fill step may have changed or expired. Close the old window, reopen the browser, navigate through the recorded canonical domain rather than a redirected mirror when the user set that order, and ask for the code only when the page is ready.

- Type the code directly into the box and submit in the same step, carrying it in the browser task text when the browser asks, never through a handoff that lets the fill step expire or change. Wait the full stated retry interval after a too frequent prompt before another code, without repeated send clicks.

## Confirm the login landed

- Stay on the landing page after a login submit before rechecking the homepage, since a premature refresh can make a landed login look like a bounce back. Tell the user a code was entered only after the page accepts it, and treat acceptance as unconfirmed until the signed in marker is seen in the same environment.

- When that environment shows a blank page, bounces back, or the task moves environments, say login could not be confirmed, treat the code as consumed, and ask for a fresh code. When a fill step changes before entry, say the code never entered the box. Never ask for a password in chat.

- Report only what the login page showed when a login fails or bounces back. When it gives no reason, say so and do not supply a guessed cause such as an uncleared account restriction, which sends the user waiting for a recovery that may not be happening.

- Keep login codes out of logs and skills, and treat each code as single use.

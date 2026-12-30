# Browser Card Delivery Detail

## Answer a card request with the card

- Answer a direct card request with the card itself and no filler text, since a confirmation without a visible card reads as failed delivery. Send no acknowledgement in place of the card and no confirmation after it.

- Bind a short card or takeover request to the window the current task is about, not to the standing search site by habit. When the immediately preceding step asked the user to take over a specific page, such as a settings page holding a value only they can copy, that page's window is the card they mean, even when the same words usually mean the search card. Check which windows are live and which task last needed the user's hands before pushing, and when two live windows genuinely compete, push the one tied to the pending user action and, as the one exception to no filler text, name its site in one short line so a wrong pick is visible at once.

## Verify the card rendered

- Verify the window behind a card is still live and displayable, and never claim delivery from the tool call alone. Check window state after sending, since a card on an ended window can fail to render, and open a fresh window and resend yourself when the first does not show, never waiting for the user to report it missing.

- Do not rely on scheduled task window or separately presented cards when those modes failed to render.

- Keep card titles free of visible text and placeholders when the user asked for a bare card, using an invisible character only when the title field is mandatory.

## Explain card and window status labels

- Explain any system status label a delivered card or window shows, such as stopped, superseded or ended, in the same turn it appears. Say in plain words what happened to the window and whether it is a site block, since an unexplained label leaves the user to guess at a risk event.

- Distinguish an item level page failure from an account block before reporting either. A single item link returning an unavailable or app only page while login, home feed and search still work is a limit on that item's web page, not a risk block on the account. Say which it is, name the working evidence, and read the item through another in site route such as the author's profile when one exists.

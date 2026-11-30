# App code
- Inline handlers inside HTML attributes: build URLs with single quotes plus escaping. `JSON.stringify` adds double quotes that close the attribute, and the button silently does nothing.
- Anything that depends on account state (trial, subscribed, cancelled) checks every state. Don't show "Free trial" to a subscriber.
- Starting a trial should send a welcome email that says when reminders will arrive (before the trial ends and before each renewal).
- A function that closes a panel does nothing when no panel is open. An action called from a confirm dialog also closed the panel, so it closed twice, and the second close ran `history.back()` and reloaded the whole page. Check every function a confirm dialog calls, and test it by calling the close function twice in a row and confirming the page did not reload.
- Any "the person acted" listener (for example the one that wakes up sync) also listens to `click`, `input` and `change`, because assistive technology activates controls without pointer or key events.
- Pick items by `id`, never by name or position. Two patients with the same name were mixed up.
- A function passed to `.map` that takes an optional flag reads the array index as that flag. Check for an explicit value (`flag === "mv"`), not truthiness.
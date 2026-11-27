# Copilot instructions

Single-file space exploration quiz: everything lives in `index.html` (HTML, CSS, JS). There is no build, lint, or test tooling. To run it, open the file in a browser (`file://`).

## Architecture

- Questions are the `Q` array: `[question, [options], correctIndex]`. Add or change questions there; the "of 10" total derives from `Q.length`.
- Flow is `start()` → `show()` → `pick(k)` → Next → `finish()`. `finish()` maps the score to an emoji and message via a threshold table.
- Two sections toggle with `hidden`: `#quiz` and `#res`. The `[hidden]{display:none!important}` rule must stay.
- The status panel (`.hud`: count, score, progress bar) is intentionally dark in both themes.

## Rules

- Keep it one file with no dependencies, no server, no build step.
- Keep both themes working: use the CSS variables in `:root` and the `prefers-color-scheme: dark` override instead of hard-coded colors.
- Body text stays sans-serif, 14–16px; the content stays in the narrow centered column (`main`, max-width 440px).
- Feedback conventions: correct = green (`.correct`), wrong = red with the shake animation (`.wrong`). Keep `prefers-reduced-motion` support.
- Keep accessibility intact: options are native `<button>`s, the progress bar has `role="progressbar"` and an `aria-label`, `#fb` is `aria-live`, and focus moves to the first option on each new question and to "Play again" on the results screen.
- After changes, smoke-test in the browser: answer one question wrong and the rest right, then check the score, feedback, results screen, and Play again.

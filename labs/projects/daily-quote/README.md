# daily-quote

Daily Quote — a single-file quote generator: fetch a random quote, keep a local log, copy or export. Built for PyLabs, no backend, no database.

| | |
|---|---|
| Preview | [Live preview](https://pyforgedev.github.io/pylabs/projects/daily-quote/) — preview shell with device widths and download button |
| App | [app.html](https://pyforgedev.github.io/pylabs/projects/daily-quote/app.html) — the single-file app itself, 33.9 KB |
| Stack | Plain HTML/CSS/JS, Google Fonts, DummyJSON quotes API with local fallback |
| License | MIT (see repository root `LICENSE`) |

## Features

- Random quote generator: DummyJSON live feed with automatic local fallback
- History saved in `localStorage`
- Copy quote to clipboard
- Export quotes to `.txt` and `.pdf`
- Dark/Light theme toggle
- Fonts: Fraunces, Space Grotesk, JetBrains Mono

## Download

Use **Download This Template** in the preview toolbar (saves as `daily-quote-app.html`), or grab the file directly:

- [app.html (Pages)](https://pyforgedev.github.io/pylabs/projects/daily-quote/app.html)
- [app.html (GitHub)](app.html)

Open the file in a browser, or deploy it as-is to GitHub Pages, Netlify, or Vercel.

## Files

- `index.html` — preview shell (toolbar, viewport toggle, download button)
- `app.html` — the app; this is the file you download and deploy

# faceforge-ai

FaceForge AI — a batch face classification demo: drop in photos, watch them move through a classification queue, and browse detection history. Single-file static app for PyLabs, no backend.

| | |
|---|---|
| Preview | [Live preview](https://pyforgedev.github.io/pylabs/projects/faceforge-ai/) — preview shell with device widths and download button |
| App | [app.html](https://pyforgedev.github.io/pylabs/projects/faceforge-ai/app.html) — single file, 31.7 KB |
| Full source | [faceforge-ai.zip (Google Drive)](https://drive.google.com/file/d/1GuUv27txCP9txXF-Nth8sfe3FEeXzIBv/view?usp=sharing) |
| Stack | Plain HTML/CSS/JS, Google Fonts |
| License | MIT (see repository root `LICENSE`) |

## Features

- Multi-image upload (JPEG, PNG, WebP) via picker or drag-and-drop
- Classification queue with per-file status, label, and confidence
- Detection history with filter pills and a detail modal
- Self-contained: state is simulated in the page, no network calls, no backend

## Download

Use **Download Template** in the preview toolbar — it opens this README on GitHub, where the download links live. Or grab a file directly from here:

- Single-file app: [app.html (Pages)](https://pyforgedev.github.io/pylabs/projects/faceforge-ai/app.html) · [app.html (GitHub)](app.html)
- Full project ZIP: [faceforge-ai.zip (Google Drive)](https://drive.google.com/file/d/1GuUv27txCP9txXF-Nth8sfe3FEeXzIBv/view?usp=sharing)

## Files

- `index.html` — preview shell (toolbar, viewport toggle, Download button → this README on GitHub)
- `app.html` — the app; this is the file you download and deploy

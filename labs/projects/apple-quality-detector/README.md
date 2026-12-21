# apple-quality-detector

Apple Quality Detector & Automatic Counting (AQUADATING) — an interactive preview of a Flask + YOLOv8 team app that classifies apples as Fresh / Stale, counts them automatically, and simulates the real-time camera feed. Built as a team project; credits below.

| | |
|---|---|
| Preview | [Live preview](https://pyforgedev.github.io/pylabs/projects/apple-quality-detector/) |
| Full source | [apple-quality-detector.zip (Google Drive, request access)](https://drive.google.com/file/d/1AL9BQisZKs069IzJTlprHWTWKTp6391w/view?usp=drive_link) |
| Stack | Flask, YOLOv8 (`best.pt`), OpenCV + MJPEG, Pillow, Bootstrap 4 (preview is plain HTML/CSS/JS) |
| License | MIT (see repository root `LICENSE`) |

## What the preview covers

- Batch image inspection: Fresh / Stale classification with bounding boxes and automatic counting
- Telemetry: total apples, freshness score, Fresh vs Stale ratio
- Simulated conveyor camera (MJPEG `/video_feed` walkthrough) with confidence threshold
- Upload your own apple photos (JPG, PNG, WEBP) for a local annotation simulation
- Snapshot export as PNG

## Download

The **Download This Template** button in the preview opens this README on GitHub. The project ZIP lives on Google Drive and is access-restricted — open the link and use **Request access** with your Google account:

- Full project ZIP: [apple-quality-detector.zip (Google Drive)](https://drive.google.com/file/d/1AL9BQisZKs069IzJTlprHWTWKTp6391w/view?usp=drive_link)

## Credits

Team project. Roles from the original repository README:

1. Bagus Dwi Prasetya — Modeling & Evaluation
2. Dellya Dievha Paramytha — Data Exploration
3. Masyura Fanni Ramadhan — Deployment
4. Natasya Nurhadiyanti — Modeling & Evaluation
5. Risma Dwi Zulianti — Data Acquisition
6. Satria Dioufan Artha Desanta — UI/UX

## Files

- `index.html` — the self-contained interactive preview (no build step, no server)

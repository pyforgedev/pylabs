# tomato-leaf-disease

Tomato Leaf Disease Detection — an interactive preview of a Flask + YOLOv11 team app that detects 10 classes of tomato leaf disease, counts detections per class, and exports annotated results. Built as a team project; credits below.

| | |
|---|---|
| Preview | [Live preview](https://pyforgedev.github.io/pylabs/projects/tomato-leaf-disease/) |
| Full source | [tomato-leaf-disease-app.zip (Google Drive, request access)](https://drive.google.com/file/d/1BOqBqLgGdWsQjDIVrVMYPeZUxtro45uF/view?usp=drive_link) |
| Stack | Python 3.11, Flask 3.1, Ultralytics (YOLOv11), Pillow (preview is plain HTML/CSS/JS) |
| License | MIT (see repository root `LICENSE`) |

## What the preview covers

- 10 disease classes: Bacterial Spot, Early Blight, Healthy, Late Blight, Leaf Miner, Leaf Mold, Mosaic Virus, Septoria, Spider Mites, Yellow Leaf Curl Virus
- Detection dashboard with bounding boxes, per-class distribution, and `/predict` summary (status, total boxes, sick vs healthy)
- Confidence threshold and treatment recommendations
- Upload your own leaf photos (JPG/PNG) for a local annotation simulation
- Save annotated result as PNG

## Download

The **Download This Template** button in the preview opens this README on GitHub. The project ZIP lives on Google Drive and is access-restricted — open the link and use **Request access** with your Google account:

- Full project ZIP: [tomato-leaf-disease-app.zip (Google Drive)](https://drive.google.com/file/d/1BOqBqLgGdWsQjDIVrVMYPeZUxtro45uF/view?usp=drive_link)

## Credits

Team project. Contributors from the original repository README:

1. Masyura Fanni Ramadhan (21081010103)
2. Izzudin Adian Khusaini (21081010014)

## Files

- `index.html` — the self-contained interactive preview (no build step, no server)

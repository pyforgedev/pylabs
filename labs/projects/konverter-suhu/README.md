# konverter-suhu

Konverter Suhu — an interactive preview of an Android temperature converter built with Kotlin, Jetpack Compose, and Material 3. Three converter patterns in one browser demo: Stateful, Stateless, and Two-Way Celsius/Fahrenheit.

| | |
|---|---|
| Preview | [Live preview](https://pyforgedev.github.io/pylabs/projects/konverter-suhu/) |
| Full source | [konverter-suhu-app.zip (Google Drive)](https://drive.google.com/file/d/1fNp90qgJmEBPOGcNGRowPtL02lJF9TLU/view?usp=sharing) |
| Stack | Kotlin, Jetpack Compose, Material 3 (preview is plain HTML/CSS/JS) |
| License | MIT (see repository root `LICENSE`) |

## Features

- **Stateful Converter** — `remember { mutableStateOf }` flow with live Celsius/Fahrenheit output
- **Stateless Converter** — hoisted state, input passed down as parameters
- **Two Way Converter** — edit either Celsius or Fahrenheit and the other updates
- Thermal marker with zone label, inspector panel mirroring each state
- Phone / Tablet / Full View viewport modes, Light M3 / Dark M3 theme toggle

## Download

The **Download This Template** button in the preview opens this README on GitHub, where the full project ZIP lives:

- Full project ZIP: [konverter-suhu-app.zip (Google Drive)](https://drive.google.com/file/d/1fNp90qgJmEBPOGcNGRowPtL02lJF9TLU/view?usp=sharing)

## Files

- `index.html` — the self-contained interactive preview (no build step, no server)

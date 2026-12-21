# pylabs

Labs, templates, and experiments. A small monorepo managed with [uv](https://docs.astral.sh/uv/).

## Requirements

- Python >= 3.12
- uv

## Labs

| Lab | Kind | Description | Preview | Source |
|---|---|---|---|---|
| [medshop](labs/projects/medshop/) | project | Health-supplies storefront, PHP + MySQL, Docker-ready | [Live preview](https://pyforgedev.github.io/pylabs/projects/medshop/) · [index.html](labs/projects/medshop/index.html) | [Download](labs/projects/medshop/README.md#download) |
| [naive-bayes-classifier](labs/projects/naive-bayes-classifier/) | project | PHP + MySQL naive Bayes applicant classifier walkthrough | [Live preview](https://pyforgedev.github.io/pylabs/projects/naive-bayes-classifier/) | [Download](labs/projects/naive-bayes-classifier/README.md#download) |
| [invers-matriks-kofaktor](labs/projects/invers-matriks-kofaktor/) | project | 3x3 matrix inverse calculator with cofactor/adjoint steps | [Live preview](https://pyforgedev.github.io/pylabs/projects/invers-matriks-kofaktor/) | [Download](labs/projects/invers-matriks-kofaktor/README.md#download) |
| [apple-quality-detector](labs/projects/apple-quality-detector/) | project | Flask + YOLOv8 apple quality detector and counter (team project) | [Live preview](https://pyforgedev.github.io/pylabs/projects/apple-quality-detector/) | [Download](labs/projects/apple-quality-detector/README.md#download) |
| [tomato-leaf-disease](labs/projects/tomato-leaf-disease/) | project | Flask + YOLOv11 tomato leaf disease detector (team project) | [Live preview](https://pyforgedev.github.io/pylabs/projects/tomato-leaf-disease/) | [Download](labs/projects/tomato-leaf-disease/README.md#download) |
| [daily-quote](labs/projects/daily-quote/) | project | Single-file quote generator with history and export | [Live preview](https://pyforgedev.github.io/pylabs/projects/daily-quote/) | [Download](labs/projects/daily-quote/README.md#download) |
| [faceforge-ai](labs/projects/faceforge-ai/) | project | Batch face classification demo with queue and history | [Live preview](https://pyforgedev.github.io/pylabs/projects/faceforge-ai/) | [Download](labs/projects/faceforge-ai/README.md#download) |
| [konverter-suhu](labs/projects/konverter-suhu/) | project | Kotlin/Compose temperature converter preview: stateful, stateless, two-way | [Live preview](https://pyforgedev.github.io/pylabs/projects/konverter-suhu/) | [Download](labs/projects/konverter-suhu/README.md#download) |
| [lsp-onlineshop](labs/projects/lsp-onlineshop/) | project | Vue 3 + Express + MySQL online shop walkthrough: customer, admin, sub-admin | [Live preview](https://pyforgedev.github.io/pylabs/projects/lsp-onlineshop/) | [Download](labs/projects/lsp-onlineshop/README.md#download) |
| [portfolio](labs/templates/portfolio/) | template | Four single-file portfolio templates with a preview gallery | [Live gallery](https://pyforgedev.github.io/pylabs/templates/portfolio/) | [Download](labs/templates/portfolio/README.md#download) |
| [error-pages](labs/templates/error-pages/) | template | Two single-file error page templates with a preview gallery | [Live gallery](https://pyforgedev.github.io/pylabs/templates/error-pages/) | [Download](labs/templates/error-pages/README.md#download) |

## Quickstart

```bash
uv sync
uv run ruff check .
```

## Layout

```
pylabs/
├── labs/
│   ├── projects/<name>/     # apps, demos, walkthrough previews
│   └── templates/<kind>/    # template galleries
├── .github/
│   ├── workflows/pages.yml  # publishes every labs/<kind>/<name>/index.html
│   └── pages/index.html     # hub page template
├── pyproject.toml           # workspace root: dev tools and lint config
├── CHANGELOG.md             # Keep a Changelog
├── CONTRIBUTING.md          # layout rules and PR checklist
└── LICENSE                  # MIT
```

## Adding a lab

Create `labs/projects/<name>/` or `labs/templates/<kind>/`. Keep a static preview at `index.html` in that folder and add a `README.md`. Python labs also get a `pyproject.toml`, code under `src/<package>/`, and tests under `tests/`. Full rules in `CONTRIBUTING.md`.

## License

MIT — see `LICENSE`.

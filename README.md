# pylabs

Python labs and experiments. A small monorepo of self-contained labs, managed with [uv](https://docs.astral.sh/uv/).

## Requirements

- Python >= 3.12
- uv

## Labs

| Lab | Description | Preview | Source |
|---|---|---|---|
| [medshop](labs/medshop/) | Health-supplies storefront, PHP + MySQL, Docker-ready | [Live preview](https://pyforgedev.github.io/pylabs/) · [index.html](labs/medshop/index.html) | [ZIP (Google Drive)](https://drive.google.com/file/d/1a_gNp4FaPXU_w4FgHTxaBymXxKREH_w_/view?usp=drive_link) |

## Quickstart

```bash
uv sync
uv run ruff check .
```

## Layout

```
pylabs/
├── labs/            # one directory per lab (uv workspace member)
├── pyproject.toml   # workspace root: dev tools and lint config
├── CHANGELOG.md     # Keep a Changelog
├── CONTRIBUTING.md  # layout rules and PR checklist
└── LICENSE          # MIT
```

## Adding a lab

Create `labs/<lab-name>/` with its own `pyproject.toml`, code under `src/<package>/`, and tests under `tests/`. Then run `uv sync`. Full rules in `CONTRIBUTING.md`.

## License

MIT — see `LICENSE`.

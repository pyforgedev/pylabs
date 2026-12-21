# pylabs

Python labs and experiments. A small monorepo of self-contained labs, managed with [uv](https://docs.astral.sh/uv/).

## Requirements

- Python >= 3.12
- uv

## Labs

| Lab | Description | Preview | Source |
|---|---|---|---|
| [medshop](labs/medshop/) | Health-supplies storefront, PHP + MySQL, Docker-ready | [Live preview](https://pyforgedev.github.io/pylabs/medshop/) · [index.html](labs/medshop/index.html) | [Download](labs/medshop/README.md#download) |
| [portfolio-templates](labs/portfolio-templates/) | Four single-file portfolio templates with a preview gallery | [Live gallery](https://pyforgedev.github.io/pylabs/portfolio-templates/) | [Download](labs/portfolio-templates/README.md#download) |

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

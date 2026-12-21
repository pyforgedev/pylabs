# Labs

Labs are grouped by kind:

```
labs/
├── projects/<name>/     # apps, demos, walkthrough previews (e.g. medshop)
└── templates/<kind>/    # template galleries (e.g. portfolio)
```

A lab that ships a static preview keeps it at `labs/<kind>/<name>/index.html`. The Pages workflow publishes every such folder at `https://pyforgedev.github.io/pylabs/<kind>/<name>/`.

Python labs are uv workspace members:

```
labs/<kind>/<name>/
├── pyproject.toml
├── src/<package>/
└── tests/
```

Non-Python labs (static previews, PHP, etc.) need no `pyproject.toml`; list them under `exclude` in the root `pyproject.toml`.

Run `uv sync` from the repo root after adding or renaming a Python lab.
See `CONTRIBUTING.md` for the checklist.

# Labs

One directory per lab. Each lab is a uv workspace member and is self-contained:

```
labs/<lab-name>/
├── pyproject.toml
├── src/<package>/
└── tests/
```

Run `uv sync` from the repo root after adding or renaming a lab.
See `CONTRIBUTING.md` for the checklist.

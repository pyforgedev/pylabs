# Contributing

Thanks for taking a look at pylabs. This repo is a Python monorepo of small, self-contained labs. Keep changes focused and reversible.

## Layout

```
pylabs/
├── labs/
│   ├── projects/<name>/     # apps, demos, walkthrough previews
│   └── templates/<kind>/    # template galleries
├── pyproject.toml   # workspace root: dev tools and lint config
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

## Adding a lab

1. Pick a folder: `labs/projects/<name>/` for apps and previews, `labs/templates/<kind>/` for template galleries (lowercase, hyphenated).
2. If the lab has Python code: add a `pyproject.toml` with `name = "<name>"` and `requires-python = ">=3.12"`, put code in `src/<package>/` and tests in `tests/`.
   Non-Python labs (static previews, PHP, etc.) need no `pyproject.toml`; add them to `exclude` in the root `pyproject.toml` so the uv workspace skips them.
3. If the lab has a static preview at `index.html`, the Pages workflow publishes it at `https://pyforgedev.github.io/pylabs/<path>/` automatically.
4. Downloads: if the lab ships a ZIP hosted outside the repo (e.g. Google Drive), link it only from the lab README's `## Download` section. Preview buttons and the root README Labs table point to the lab README (`<path>#download`), never straight to Drive.
5. Add a `README.md` in the lab folder and a row in the root `README.md` Labs table.
6. Run `uv sync` from the repo root after adding a Python lab.
7. Add a line under `[Unreleased]` in `CHANGELOG.md`.

## Development

```bash
uv sync          # install dev tools and all workspace members
uv run ruff check .
uv run ruff format --check .
uv run pytest    # if a lab defines tests
```

## Branches

- `feat/<scope>` — new lab or feature
- `fix/<scope>` — bug fix
- `docs/<scope>` — documentation only
- `chore/<scope>` — tooling, config, maintenance

Keep branches short-lived and based on `main`.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <summary>
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `perf`, `ci`.
Scope is usually the lab name (e.g. `feat(scratchpad): add csv loader`).

## Pull requests

Before opening a PR:

- [ ] `uv run ruff check .` passes
- [ ] `uv run ruff format --check .` passes
- [ ] Tests added or updated for behaviour changes, and they pass
- [ ] `CHANGELOG.md` updated under `[Unreleased]`
- [ ] No secrets, credentials, or large data files committed
- [ ] PR description explains what changed and why, with a short test plan

PR rules:

- One concern per PR. Split refactors from features.
- PRs are squash-merged; the PR title must be a valid Conventional Commit.
- CI must be green before merge.
- At least one review approval is required for changes outside your own lab.
- Keep diffs small; unrelated formatting or renames belong in their own PR.
- Update docs (`README.md`, lab `README.md`) when behaviour or usage changes.

## License

By contributing, you agree that your contributions are licensed under the MIT License (see `LICENSE`).

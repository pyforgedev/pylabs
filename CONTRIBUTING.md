# Contributing

Thanks for taking a look at pylabs. This repo is a Python monorepo of small, self-contained labs. Keep changes focused and reversible.

## Layout

```
pylabs/
├── labs/            # one directory per lab, each a uv workspace member
│   └── <lab-name>/
│       ├── pyproject.toml
│       ├── src/<package>/
│       └── tests/
├── pyproject.toml   # workspace root: dev tools and lint config
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

## Adding a lab

1. Create `labs/<lab-name>/` (lowercase, hyphenated).
2. If the lab has Python code: add a `pyproject.toml` with `name = "<lab-name>"` and `requires-python = ">=3.12"`, put code in `labs/<lab-name>/src/<package>/` and tests in `labs/<lab-name>/tests/`.
   Non-Python labs (static previews, PHP, etc.) need no `pyproject.toml`; add them to `exclude` in the root `pyproject.toml` so the uv workspace skips them.
3. Run `uv sync` from the repo root so the workspace picks it up.
4. Add a line under `[Unreleased]` in `CHANGELOG.md`.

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

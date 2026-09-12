# CI and Testing

`.github/workflows/tests.yml` — runs on every push and pull request.

## Two jobs

### `test`

Against a real Postgres service container:
1. `uv sync --frozen --all-groups`
2. Django system checks (`manage.py check`)
3. Missing-migration check (`makemigrations --check --dry-run`) — fails the build if a model change wasn't captured in a migration
4. Apply migrations
5. Run the fast unit suite (`pytest -q` — excludes `temporal_integration`-marked tests via `pytest.ini`'s `addopts`)
6. `ruff check migration scripts`

### `temporal-integration`

Runs after `test` passes. Additionally:
1. Installs the Temporal CLI via its official install script
2. Starts a Temporal dev server in headless mode, polling `temporal operator cluster health` until it responds
3. Runs `pytest -m temporal_integration -q` — the tests that need a live Temporal server (see [[Temporal Orchestration]], [[Cutover Workflow]], [[Security]] for what these actually verify)

## Why every command was tested locally before trusting the YAML

Before this workflow was ever pushed, every individual step was run locally against a **genuinely fresh** environment — a throwaway Postgres container (not the persistent dev database), and a Temporal CLI installed to an isolated directory (not the existing brew installation) — including the exact retry loop CI uses to wait for the Temporal server to become healthy. Then the workflow was pushed and watched to completion with `gh run watch`, rather than assumed to work because the local commands passed.

**This caught a real bug on the very next push**: deleting the `keda-scaler/` directory (see [[Design Decisions and Lessons Learned]]) left the CI lint step still referencing `keda-scaler/server.py`/`keda-scaler/test_server.py`, which no longer existed. The break was caught by watching that push's CI run, not assumed away.

## Local test commands

```bash
uv run pytest -q                          # fast suite, no external deps
uv run pytest -m temporal_integration -q  # needs `temporal server start-dev`
uvx ruff check migration scripts
```

## Test count and organization

Tests live alongside the code they test (`test_*.py` next to the module, not in a separate top-level test tree), plus `migration/tests/` for cross-cutting DB-integration tests that don't belong to one module. `pytest.ini`'s `python_files` pattern picks up both.

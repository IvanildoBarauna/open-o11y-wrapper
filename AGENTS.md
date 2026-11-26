# Repository Guidelines

## Project Structure & Module Organization

This is a Poetry-managed Python package for wrapping OpenTelemetry traces, metrics, and logs. Production code lives in `src/otel_wrapper/`: domain services and DTOs are under `domain/`, OpenTelemetry implementations under `infrastructure/adapters/`, and exporter interfaces under `infrastructure/ports/`. `builder.py` and `deps_injector.py` expose the assembled wrapper. Unit tests are in `tests/unit/`, with shared fixtures and mocks in `tests/conftest.py` and `tests/mocks.py`. CI and release workflows are in `.github/workflows/`.

## Build, Test, and Development Commands

Use Python 3.9+ and install dependencies with Poetry:

```bash
poetry install --no-interaction
poetry run pytest -v                 # Run the test suite
poetry run black --check src tests   # Verify formatting
pre-commit run --all-files           # Run repository hooks, if installed
poetry build                         # Build wheel and source distribution
```

The GitHub Actions workflow runs pytest and Black on Python 3.9, 3.10, and 3.11. Use `poetry run python` for local package experiments; the public factory is `otel_wrapper.deps_injector.wrapper_builder`.

## Coding Style & Naming Conventions

Follow Black formatting with four-space indentation and standard Python naming: `snake_case` for functions, methods, and modules; `PascalCase` for classes; and uppercase names for constants. Keep service behavior behind the domain interfaces and OpenTelemetry-specific details in infrastructure adapters. Add type hints to public methods and short docstrings where behavior is non-obvious.

## Testing Guidelines

Tests use pytest and `unittest.mock`/`pytest-mock`. Name files `test_*.py`, classes `Test*`, and functions `test_*`, matching `pytest.ini`. Prefer isolated unit tests with fixtures and mocked exporters; cover new service behavior and configuration branches. No coverage threshold is configured, so include focused regression tests for every bug fix.

## Commit & Pull Request Guidelines

Recent commits use concise categorized prefixes such as `feat:`, `fix:`, `test:`, `refactor:`, `style:`, `chore:`, and `ci:` (for example, `test: add unit tests for exporter`). Keep commits small and focused. Pull requests should explain the behavior change, link the relevant issue when available, include tests for changed behavior, and confirm `pytest` and Black pass. Update the README when public APIs or environment variables change.

## Security & Configuration Tips

Telemetry endpoints and log levels are configured through `OTEL_EXPORTER_OTLP_*`, `OTEL_LOG_LEVEL`, and `__SCOPE__`. Never commit credentials or tokens; use local environment variables. Keep endpoint and exporter changes covered by mocked tests so the suite does not contact real collectors.

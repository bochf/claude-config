---
paths:
  - "**/*.{py,pyi}"
  - "pyproject.toml"
  - "**/conftest.py"
---

# Python Rules

## Version and Tooling

- Target the version in `pyproject.toml` `requires-python`; do not use features newer than that.
- `uv` manages environments and dependencies. Never `pip install` into the system or global Python.
  - Runtime dependency: `uv add <pkg>`; dev-only: `uv add --dev <pkg>`. Commit `uv.lock`.
- `ruff format` is authoritative for formatting; `ruff check` for linting. Run both on changed files.
- `mypy` (strict mode, configured in `pyproject.toml`) must pass on `python/src`.

## Style

- Follow PEP 8 naming: `snake_case` functions and variables, `PascalCase` classes, `UPPER_SNAKE_CASE` constants, `_leading_underscore` for private.
- Type hints on every function signature in `python/src`. Avoid `Any`; if unavoidable, comment why.
- Use `pathlib.Path` for paths, f-strings for formatting, `dataclasses` (or the project's existing model library) for structured data.
- Absolute imports only; no wildcard imports.
- No mutable default arguments. Use `None` and create the object inside the function.
- Never use bare `except:` or `except Exception: pass`. Catch specific exceptions and either handle, log, or re-raise with context (`raise ... from err`).
- Library code uses `logging` (module-level `logger = logging.getLogger(__name__)`), never `print`.
- Use context managers (`with`) for files, locks, and connections.

## Package Structure

- src layout: importable code lives only in `python/src/<pkg>/`.
- Importing a module must have no side effects (no I/O, no network, no global configuration).
- Each package's public API is re-exported in `__init__.py` and listed in `__all__`.
- Command-line entry points are declared in `[project.scripts]`, implemented in a `cli.py` with a `main()` function.
- Doc comments: Google-style docstrings on all public modules, classes, and functions.

## Python Tests

- Framework: pytest. Tests for `python/src/<pkg>/io/reader.py` go in `python/tests/io/test_reader.py`.
- Shared fixtures go in `conftest.py`; do not import fixtures from test modules.
- Use `tmp_path` for files, `monkeypatch` for environment variables, and fixed seeds for randomness.
- Use `@pytest.mark.parametrize` for input variations and `pytest.raises(ErrorType, match="...")` for error paths.
- Mark slow tests with `@pytest.mark.slow`; the default run must stay fast.
- Check coverage of new code: `uv run pytest --cov=<pkg> --cov-report=term-missing`.

## C++ Bindings (if the project has them)

- After changing C++ code exposed to Python, rebuild the extension before running pytest; stale builds cause misleading results.
- Every bound function needs at least one Python-side test, including how C++ errors surface as Python exceptions.
- Keep type stubs (`.pyi`) in sync with the bindings.
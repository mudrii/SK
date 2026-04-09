# Python Development Standards

Navigate to a project subdirectory before running commands. Check each project for its own `CLAUDE.md`.

## Environment

- Python 3.13+ on darwin/arm64
- Package manager: `uv` preferred; fall back to `pip` only if `uv` is unavailable
- Treat `pyproject.toml`, `uv.lock`, tool configs as the source of truth
- Prefer `Makefile` or `justfile` targets over raw commands when they exist

## Commands

Check each project's Makefile for exact targets. Common conventions:

```sh
make build        # build / package
make test         # pytest
make lint         # ruff check + mypy
make fmt          # ruff format
make ci           # full gate (or make check, make all)
```

After writing code:

```sh
ruff check .                     # lint — catches style, imports, complexity
ruff format .                    # format — deterministic, no debates
mypy .                           # strict type checking
pytest                           # run test suite
pytest --cov                     # when coverage is configured
uv lock                          # only when dependencies changed
```

Narrowest check first (`mypy` + `pytest`); broaden to lint and format before finishing.

## Layout

```
src/<package>/                   # src layout preferred
  __init__.py
  <domain>/                      # domain-oriented, not layer-oriented
  py.typed                       # PEP 561 marker for typed packages
tests/
  conftest.py                    # shared fixtures
  test_<module>.py               # mirrors src structure
  acceptance/                    # optional acceptance/e2e suites
pyproject.toml                   # single source of truth for metadata, deps, tool config
```

Domain-oriented modules as default. Avoid `helpers`, `utils`, `common`.

## Style

- Formatting is mechanical: `ruff format` — do not hand-format
- Standard library first; well-maintained third-party only with justification
- Concrete types over premature abstractions; private by convention (`_prefix`)
- Protocols for structural typing; ABCs only when shared state or default behavior is needed
- Early returns; whitespace to separate phases; functions readable in one pass
- See `.claude/rules/python-patterns.md` for naming, API design, and type system rules

## Types

- `strict` mypy mode at minimum; additionally enable `--warn-unreachable` (not included in `--strict`)
- No `Any` — use `object`, generics, `Protocol`, `Union`, `TypeVar`, or narrower types
- Validate untrusted input at boundaries with Pydantic or manual validation; strict types inward
- Explicit return types on public functions; explicit parameter types always

## Errors

- Raise specific exceptions with context; never bare `except:` — it catches `SystemExit` and `KeyboardInterrupt`
- `except Exception:` without re-raise only at top-level boundary handlers; re-raise or handle specifically elsewhere
- Custom exception hierarchies for domain errors; stdlib exceptions for programming errors
- `raise ... from err` to preserve cause chains
- Never swallow errors; never log secrets

## Context Managers

- `with` for all resource management (files, connections, locks, transactions)
- `contextlib.contextmanager` for custom cleanup; `contextlib.suppress` only for known-safe cases
- `async with` for async resources

## Concurrency

- Only when it measurably helps; prefer `asyncio` for I/O-bound, `multiprocessing` for CPU-bound
- Every task needs a cancellation path; use `asyncio.TaskGroup` for structured concurrency
- Never nest `asyncio.run()` calls; one event loop per thread; prefer `asyncio.run()` as the single entry point
- No shared mutable state across threads without locks; prefer message passing
- `concurrent.futures` for simple parallelism; avoid raw `threading` unless necessary

## Testing

- ATDD first for user-visible changes; TDD for next increment
- `pytest` with fixtures for DI; `conftest.py` for shared setup
- Behavior-focused tests; deterministic seams; no sleep-based flakiness
- Parametrize for table-driven style; separate unit, integration, and acceptance layers
- Doctests for public API examples when they improve discoverability

Minimum gate:

```sh
ruff format --check .
ruff check .
mypy .
pytest
```

## Review Rejects

`Any` without justification · bare `except:` · mutable default arguments · hardcoded secrets/tokens/paths · global mutable state · hidden dependencies · `import *` · untested behavior changes · bare `# type: ignore` without error code · missing type annotations on public API · speculative abstractions · transport in domain logic · secrets in code

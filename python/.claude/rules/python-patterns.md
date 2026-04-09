# Python Patterns and Style Reference

Detailed conventions that complement `CLAUDE.md`. The py-rig skill owns process discipline (ATDD/TDD, DI, review workflow). This file owns language-specific style, API, type, and testing patterns.

## Python Style

- Write modern Python; match the project's minimum version and style
- Prefer Python 3.12+ type syntax in new code (see `python-idioms.md`)
- `snake_case` for functions, methods, variables, modules; `PascalCase` for classes; `UPPER_SNAKE_CASE` for module-level constants
- Boolean names should read clearly: `is_`, `has_`, `can_`, `should_` prefixes
- Private by convention: `_prefix` for internal APIs; avoid `__mangling` unless preventing subclass collision
- Prefer `pathlib.Path` over `os.path`; `f-strings` over `format()` or `%`
- Prefer comprehensions and generator expressions over `map`/`filter` with lambdas when readability improves
- Use `match`/`case` for multi-branch dispatch on structured data; prefer `if`/`elif` for simple conditions
- Prefer `dataclasses` for plain data; Pydantic for validated external input
- Use `enum.Enum` and `enum.StrEnum` for fixed sets of values; avoid stringly typed state
- Use `functools` and `itertools` idioms when they improve clarity; do not golf readability away
- Explicit imports; no `import *` outside `__init__.py` re-exports
- Import order: stdlib, third-party, local — let `ruff` enforce

## Type System

- `strict` mypy is the baseline; every public function has explicit parameter and return types
- No `Any` in domain code; use `object`, `Protocol`, generics, `Union`, or narrower types
- `Protocol` for structural typing at dependency boundaries; prefer over ABCs when no shared state or default behavior is needed
- `TypeVar`, `ParamSpec`, `TypeVarTuple` for generic APIs; bound or constrain when practical
- Use `type` statement (3.12+) for type aliases: `type Vector = list[float]`
- `NewType` for distinct types uses plain assignment: `UserId = NewType("UserId", int)` — do not combine with the `type` statement
- `@override` decorator (3.12+) on every overridden method
- `NewType` for domain IDs, units, and concepts that should not mix
- `TypeIs` (3.13) for custom narrowing functions; prefer over `TypeGuard` (3.10) in new code — `TypeIs` narrows both branches
- `Literal` for constrained string/int values; `Final` for immutable module-level bindings
- `Never` (3.11) for the bottom type in parameters and impossible branches; `NoReturn` for return annotations on functions that always raise — both are equivalent to type checkers but convention differs
- Avoid `cast()` unless unavoidable; prefer narrowing or restructuring
- `# type: ignore[code]` requires a specific error code and inline justification

## Design and Dependencies

- Open/Closed Principle: extend through composition, Protocols, and config instead of modifying stable code paths
- Prefer composition over inheritance; keep inheritance hierarchies shallow
- DI to manage code relationships: pass dependencies as arguments or constructor parameters
- Inject where it improves testability or keeps domain logic independent from infrastructure
- Do not hardcode secrets, tokens, URLs, ports, file paths, or environment-specific IDs
- Reuse existing utilities and dependencies before adding new packages
- Do not add a dependency unless the project does not already solve the problem
- Do not create parallel helpers or wrappers when the project has a standard way

## Error Handling Detail

- Raise domain-specific exceptions for business rule violations
- Use stdlib exceptions (`ValueError`, `TypeError`, `KeyError`) for programming errors and invalid arguments
- `raise NewError("context") from original_err` to preserve cause chains
- Never bare `except:` — catches `SystemExit` and `KeyboardInterrupt`
- `except Exception:` without re-raise is acceptable only at top-level boundary handlers (CLI entry points, web request handlers, task runners); everywhere else, re-raise or handle specifically
- `contextlib.suppress(SpecificError)` only for known-safe suppression
- Keep error messages actionable and specific enough to debug
- Never log secrets, tokens, credentials, or sensitive payloads
- Do not add defensive branches for impossible states unless evidence exists

## Testing Patterns

- `pytest` as the framework; use fixtures for setup and dependency injection
- Prefer the smallest test scope: unit for pure logic, integration for adapters, acceptance for user-visible flows
- Follow the project's existing test style for naming, fixtures, and assertions
- `@pytest.mark.parametrize` for table-driven tests; direct narrative tests when variation is not the point
- Fixtures over monkeypatch for dependency injection; monkeypatch only for environment and module-level state
- `tmp_path` fixture for filesystem tests; `freezegun` or `time_machine` for time-dependent tests
- Fakes and stubs over mocks; test behavior not implementation
- Avoid `unittest.mock.patch` on internals; prefer injecting the dependency
- Doctests for public API examples when they improve documentation discoverability
- Do not add broad new test infrastructure for a small local fix
- Do not fix unrelated failing tests unless they block the requested change
- Inspect the diff before updating snapshots, fixtures, or generated files

## Async Patterns

- `asyncio` for I/O-bound concurrency; `multiprocessing` or `concurrent.futures.ProcessPoolExecutor` for CPU-bound
- `asyncio.TaskGroup` (3.11+) for structured concurrency; avoid bare `create_task` without cancellation handling
- `asyncio.gather(return_exceptions=True)` when all tasks must complete regardless of individual failures — `TaskGroup` has no equivalent
- `async with` for async context managers; `async for` for async iteration
- Never nest `asyncio.run()` calls; use one event loop per thread; prefer `asyncio.run()` or `asyncio.Runner` as the single entry point
- Use `anyio` when the project supports multiple async backends

## Common Patterns

- **Logging**: prefer `structlog` or stdlib `logging` with structured output for new code; match existing convention in existing projects. Never log secrets.
- **Config**: no hardcoded values. Load and validate at startup with `pydantic-settings` (`from pydantic_settings import BaseSettings`) or equivalent. Secrets from env or secret manager.
- **HTTP**: set client timeouts deliberately. Always use context managers for sessions and connections.
- **Database**: parameterized queries only. Explicit transactions. Always close connections.
- **Security**: `pip-audit` (PyPA, free, uses OSV database) for dependency vulnerability scanning; include in CI.
- **CLI**: `click` or `typer` matching existing convention; `argparse` for zero-dep tools. Structured error output to stderr.

## Project Profiles

- **Library packages**: small stable APIs, typed throughout, strong docstrings, `py.typed` marker, additive feature sets, no leaked internals
- **Backend services**: fail fast on invalid config, propagate cancellation and timeouts, structured logging and metrics, transport != domain
- **CLI apps**: stable exit codes, clear stderr errors, no TTY assumptions for non-interactive use, machine-readable output when designed for piping
- **Data / ML pipelines**: reproducible environments, explicit dependency versions, typed schemas for data contracts, deterministic where possible

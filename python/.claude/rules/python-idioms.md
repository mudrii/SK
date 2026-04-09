# Python 3.13 Idioms and Modern Patterns

Write modern Python — never generate pre-3.12 patterns when the project's `requires-python` allows it.

## Type Syntax (3.12+)

```python
# type alias statement — replaces typing.TypeAlias
type Vector = list[float]
type Callback[T] = Callable[[T], None]

# NewType creates a distinct type — use plain assignment, not the type statement
UserId = NewType("UserId", int)

# TypeVar inline syntax — replaces typing.TypeVar("T")
def first[T](items: Sequence[T]) -> T: ...

# ParamSpec inline — replaces typing.ParamSpec("P")
def decorator[**P, R](fn: Callable[P, R]) -> Callable[P, R]: ...

# TypeVarTuple inline — replaces typing.TypeVarTuple("Ts")
def broadcast[*Ts](args: tuple[*Ts]) -> tuple[*Ts]: ...
```

Always prefer the 3.12+ inline syntax for generics. Do not import `TypeVar`, `ParamSpec`, or `TypeVarTuple` from `typing` in new code unless the project targets < 3.12.

## Override (3.12+)

```python
from typing import override

class JsonParser(BaseParser):
    @override
    def parse(self, data: bytes) -> dict[str, Any]: ...
```

Use `@override` on every method that overrides a parent. Catches silent breakage when the parent changes.

## TypeIs (3.13)

```python
from typing import TypeIs

def is_str_list(val: list[object]) -> TypeIs[list[str]]:
    return all(isinstance(x, str) for x in val)
```

Prefer `TypeIs` over `TypeGuard` in new code. `TypeIs` narrows in both branches (true and false), while `TypeGuard` only narrows in the true branch.

## Deprecated (3.13)

```python
from warnings import deprecated

@deprecated("Use new_function instead")
def old_function() -> None: ...

@deprecated("Use NewClass instead")
class OldClass: ...
```

`warnings.deprecated` is a decorator for functions, methods, classes, and overloads. Set `category=None` for type-checker-only deprecation with no runtime warning.

## Exception Groups (3.11+)

```python
# Raise multiple related errors together
raise ExceptionGroup("validation errors", [
    ValueError("name is required"),
    ValueError("age must be positive"),
])

# Handle with except*
try:
    validate(data)
except* ValueError as eg:
    for err in eg.exceptions:
        log.error(str(err))
```

Use `ExceptionGroup` and `except*` when multiple independent errors should be reported together (validation, concurrent task failures).

## Structural Pattern Matching (3.10+)

```python
match command:
    case {"action": "create", "name": str(name)}:
        create(name)
    case {"action": "delete", "id": int(item_id)}:
        delete(item_id)
    case _:
        raise ValueError(f"unknown command: {command}")
```

Use `match`/`case` for multi-branch dispatch on structured data, API responses, and command patterns. Prefer `if`/`elif` for simple value comparisons.

## TaskGroup (3.11+)

```python
async with asyncio.TaskGroup() as tg:
    task1 = tg.create_task(fetch_users())
    task2 = tg.create_task(fetch_orders())
# both complete or all cancel on first failure
```

Prefer `TaskGroup` over bare `create_task` for structured concurrency with automatic cancellation. Note: `TaskGroup` cancels all tasks on first failure — use `asyncio.gather(return_exceptions=True)` when all tasks must complete regardless of individual failures.

## Dataclass Improvements

```python
from dataclasses import dataclass, field

@dataclass(frozen=True, slots=True, kw_only=True)
class OrderLine:
    product_id: str
    quantity: int = field(default=1)
    unit_price: Decimal = field(default=Decimal("0"))
```

Prefer `frozen=True` for immutable value objects, `slots=True` for memory efficiency, `kw_only=True` for clarity at call sites.

## StrEnum (3.11+)

```python
from enum import StrEnum

class Status(StrEnum):
    PENDING = "pending"
    ACTIVE = "active"
    CLOSED = "closed"
```

Prefer `StrEnum` over plain string constants for fixed string sets. Values serialize naturally to JSON.

## Self Type (3.11+)

```python
from typing import Self

class Builder:
    def with_name(self, name: str) -> Self:
        self._name = name
        return self
```

Use `Self` for fluent APIs and factory methods instead of forward references or `TypeVar` bound to the class.

## Walrus Operator

```python
# Assignment expression — avoid when it hurts readability
if (match := pattern.search(text)) is not None:
    process(match.group(1))

while chunk := file.read(8192):
    process(chunk)
```

Use walrus operator when it eliminates a redundant call or makes a loop cleaner. Do not nest or chain walrus expressions.

## Modern stdlib Preferences

| Older pattern | Modern replacement |
|---|---|
| `os.path.join` | `pathlib.Path` |
| `"{}".format(x)` | `f"{x}"` |
| `typing.Dict`, `typing.List` | `dict`, `list` (3.9+) |
| `typing.Optional[X]` | `X \| None` (3.10+) |
| `typing.Union[X, Y]` | `X \| Y` (3.10+) |
| `typing.TypeAlias` | `type` statement (3.12+) |
| `TypeVar("T")` | `def fn[T](...):` (3.12+) |
| `typing.TypeGuard` | `typing.TypeIs` (3.13) |
| `asyncio.gather` | `asyncio.TaskGroup` (3.11+) when cancel-on-failure is desired |
| `@abc.abstractmethod` only | `Protocol` when no shared state needed |
| `unittest.TestCase` | `pytest` functions with fixtures |

## uv Patterns

```sh
uv init                          # new project with pyproject.toml
uv add <package>                 # add dependency
uv add --dev <package>           # add dev dependency
uv run pytest                    # run in managed environment
uv run mypy .                    # type check in managed environment
uv lock                          # regenerate lockfile
uv sync                          # sync environment to lockfile
uv tool run ruff check .         # run tool without installing globally
```

Prefer `uv run` for all project commands to ensure the correct virtual environment and dependencies. Use `uv tool run` (or `uvx`) for one-off tool execution.

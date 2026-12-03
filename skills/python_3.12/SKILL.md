---
name: modern-python-idioms
description: Idiomatic, type-safe Python 3.12+ guidelines covering PEP 695 generics, algebraic data types, exhaustive pattern matching, structural protocols, type narrowing, descriptors, and structured concurrency.
---

# Modern Python Idioms (3.12+)

Target Python 3.12+ under strict static analysis (`basedpyright` or `mypy --strict`). Ban `Any`, `cast`, and `# type: ignore` outside isolated boundary adapters.

## 1. Value Objects & Boundary Payloads
- **Default Dataclass**: `@dataclass(frozen=True, slots=True, kw_only=True)` for domain entities and value objects. Use `@classmethod` constructors returning `Self` for invariant enforcement.
- **Boundary Payloads**: Use `TypedDict` with `ReadOnly` (PEP 705) and `NotRequired` strictly for untyped external JSON/dict payloads.
- **Collections in Signatures**: Accept abstract (`Sequence`, `Mapping`, `Iterable`, `Set` from `collections.abc`); return concrete (`list`, `dict`, `tuple`, `set`).

```python
from collections.abc import Sequence
from dataclasses import dataclass
from typing import NotRequired, ReadOnly, Self, TypedDict

@dataclass(frozen=True, slots=True, kw_only=True)
class Email:
    value: str

    @classmethod
    def parse(cls, raw: str) -> Self:
        if "@" not in raw:
            raise ValueError(f"Invalid email: {raw}")
        return cls(value=raw.strip().lower())

class UserPayload(TypedDict):
    id: ReadOnly[int]
    tags: NotRequired[Sequence[str]]
```

## 2. Algebraic Data Types (ADTs) & Pattern Matching
- **Sum Types**: Model closed state machines, commands, and events as `type` unions of frozen, slotted dataclasses. Use `kw_only=False` on small variants when positional destructuring improves `match` ergonomics.
- **Exhaustiveness**: Always terminate `match` statements over unions or `Enum` types with `case _ as unreachable: assert_never(unreachable)`.

```python
from dataclasses import dataclass
from typing import assert_never

@dataclass(frozen=True, slots=True)
class Pending:
    job_id: str

@dataclass(frozen=True, slots=True)
class Running:
    job_id: str
    progress: float

@dataclass(frozen=True, slots=True)
class Failed:
    job_id: str
    reason: str
    retryable: bool = False

type JobState = Pending | Running | Failed

def describe(state: JobState) -> str:
    match state:
        case Pending(id):
            return f"{id}: queued"
        case Running(id, pct) if pct >= 0.9:
            return f"{id}: finalizing"
        case Running(id, pct):
            return f"{id}: {pct:.0%}"
        case Failed(id, reason, retryable=True):
            return f"{id}: transient ({reason})"
        case Failed(id, reason):
            return f"{id}: fatal ({reason})"
        case _ as unreachable:
            assert_never(unreachable)
```

## 3. Generics (PEP 695 & PEP 696)
- **Syntax & Variance**: Use inline `[T]` syntax and `type` statements exclusively (variance is inferred automatically). Never import legacy `TypeVar`, `Generic`, `ParamSpec`, `TypeVarTuple`, or `TypeAlias`.
- **Bounds, Constraints & Defaults**: Upper bound `[T: Comparable]`, constrained `[S: (str, bytes)]`, defaults `[T = str]` (PEP 696).
- **Higher-Order & Variadic Generics**: Use `[**P, R]` with `Concatenate` for decorators and `[*Ts]` for variadic tuples.

```python
from collections.abc import Callable
from typing import Concatenate

type Prepend[Head, *Tail] = tuple[Head, *Tail]

def with_audit[S, **P, R](fn: Callable[Concatenate[S, P], R]) -> Callable[Concatenate[S, P], R]:
    def wrapper(self: S, *args: P.args, **kwargs: P.kwargs) -> R:
        return fn(self, *args, **kwargs)
    return wrapper
```

## 4. Protocols & Structural Subtyping
- **Ports over ABCs**: Define interfaces at the consumer boundary using `typing.Protocol`. Concrete implementations do not inherit from the `Protocol`.
- **Covariance via Properties**: Declare read-only attributes as `@property def attr(self) -> T: ...` rather than mutable attributes (`attr: T`), which force invariance.
- **Runtime Checks**: Omit `@runtime_checkable` unless structural `isinstance()` is strictly required (it checks attribute presence only, not signatures).

```python
from typing import Protocol

class Reader[ID, T](Protocol):
    @property
    def source(self) -> str: ...
    async def get(self, id: ID) -> T | None: ...
```

## 5. Narrowing, Overloads & Subtyping Discipline
- **`TypeIs` over `TypeGuard`**: Prefer `typing.TypeIs[T]` (PEP 742) to narrow *both* `if` and `else` branches; reserve `TypeGuard[T]` for non-subtype narrowing.
- **`@override`, `Self` & `LiteralString`**: Mark all subtype overrides with `@override` (PEP 698). Use `LiteralString` (PEP 675) on injection-sensitive surfaces and `@overload` for mode-dependent return types.

```python
from typing import Literal, LiteralString, TypeIs, overload, override

def is_non_empty_str(val: object) -> TypeIs[str]:
    return isinstance(val, str) and bool(val)

@overload
def run_query(sql: LiteralString, *, raw: Literal[True]) -> bytes: ...
@overload
def run_query(sql: LiteralString, *, raw: Literal[False] = ...) -> str: ...
def run_query(sql: LiteralString, *, raw: bool = False) -> str | bytes:
    return b"..." if raw else "..."
```

## 6. Typed Descriptors, Concurrency & `except*`
- **Descriptors**: Overload `__get__` to distinguish class access (`None -> Self`) from instance access (`Owner -> Value`).
- **Structured Concurrency**: Use `asyncio.TaskGroup` over `asyncio.gather`, `asyncio.timeout` for deadlines, and `except*` (`ExceptionGroup`) for concurrent error handling.

```python
import asyncio
from collections.abc import Callable, Coroutine, Iterable
from typing import Self, overload

class Lazy[Owner, Value]:
    def __init__(self, fn: Callable[[Owner], Value]) -> None:
        self._fn, self._attr = fn, ""

    def __set_name__(self, owner: type[Owner], name: str) -> None:
        self._attr = f"_{name}"

    @overload
    def __get__(self, instance: None, owner: type[Owner]) -> Self: ...
    @overload
    def __get__(self, instance: Owner, owner: type[Owner]) -> Value: ...
    def __get__(self, instance: Owner | None, owner: type[Owner]) -> Self | Value:
        if instance is None:
            return self
        if not hasattr(instance, self._attr):
            object.__setattr__(instance, self._attr, self._fn(instance))
        return getattr(instance, self._attr)

async def run_batch[T](coros: Iterable[Coroutine[object, object, T]], timeout_s: float) -> list[T]:
    try:
        async with asyncio.timeout(timeout_s), asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(c) for c in coros]
        return [t.result() for t in tasks]
    except* TimeoutError as eg:
        raise TimeoutError(f"{len(eg.exceptions)} tasks timed out") from eg
```

## 7. Anti-Patterns to Reject
- `TypeVar`, `Generic[T]`, `ParamSpec`, or `TypeAlias` instead of PEP 695 `type` and `[T]`.
- `TypeGuard` where `TypeIs` applies.
- `match` over unions or `Enum` without `case _ as unreachable: assert_never(unreachable)`.
- Mutable attributes in `Protocol` definitions when a read-only `@property` suffices.
- `asyncio.gather(..., return_exceptions=True)` instead of `asyncio.TaskGroup` and `except*`.
- Plain `str` instead of `LiteralString` on raw query or command execution surfaces.

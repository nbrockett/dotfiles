---
name: modern-python-311
description: Idiomatic, type-safe Python 3.11 guidelines covering TypeAlias/TypeVar generics, explicit variance, algebraic data types, exhaustive pattern matching, structural protocols, narrowing, descriptors, and structured concurrency.
---

# Modern Python Idioms (Python 3.11)

Start modules with `from __future__ import annotations`. Ban `Any`, `cast`, and `# type: ignore` outside isolated boundary adapters. Use `typing_extensions` for backported type-system features (`@override`, `TypeIs`, `ReadOnly`).

## 1. Value Objects & Boundary Payloads
- **Default Dataclass**: `@dataclass(frozen=True, slots=True, kw_only=True)` for domain entities and value objects. Use `@classmethod` constructors returning `typing.Self` for invariant enforcement.
- **Boundary Payloads**: Use `TypedDict` with `NotRequired` / `Required` (native in 3.11) and `typing_extensions.ReadOnly` strictly for external JSON/dict payloads.
- **Collections in Signatures**: Accept abstract (`Sequence`, `Mapping`, `Iterable`, `Set` from `collections.abc`); return concrete (`list`, `dict`, `tuple`, `set`).

```python
from __future__ import annotations
from collections.abc import Sequence
from dataclasses import dataclass
from typing import NotRequired, Self, TypedDict
from typing_extensions import ReadOnly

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
- **Sum Types**: Model closed state machines, commands, and events as explicit `TypeAlias` unions of frozen, slotted dataclasses. Use `kw_only=False` on small variants when positional destructuring improves `match` ergonomics.
- **Exhaustiveness**: Always terminate `match` statements over unions or `Enum` types with `case _ as unreachable: assert_never(unreachable)`.

```python
from __future__ import annotations
from dataclasses import dataclass
from typing import TypeAlias, assert_never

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

JobState: TypeAlias = Pending | Running | Failed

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

## 3. Generics, Variance & Variadics (Pre-PEP 695)
- **Explicit `TypeAlias` & Variance**: Annotate aliases with `: TypeAlias = ...`. Python 3.11 does not auto-infer variance: configure read-only type variables with `covariant=True` (`_co`) and consumer type variables with `contravariant=True` (`_contra`).
- **Bounds & Constraints**: Use `TypeVar("T", bound=Comparable)` for subtype bounds and `TypeVar("AnyStr", str, bytes)` for fixed constraints.
- **Higher-Order & Variadic Generics**: Use `ParamSpec` + `Concatenate` for decorators and `TypeVarTuple` (`*Ts`, PEP 646) for variadic tuples.

```python
from __future__ import annotations
from collections.abc import Callable
from typing import Concatenate, Generic, ParamSpec, TypeAlias, TypeVar, TypeVarTuple

T_co = TypeVar("T_co", covariant=True)
S = TypeVar("S")
P = ParamSpec("P")
R = TypeVar("R")
Ts = TypeVarTuple("Ts")

Prepend: TypeAlias = tuple[S, *Ts]

class Box(Generic[T_co]):
    def __init__(self, value: T_co) -> None:
        self._value = value

def with_audit(fn: Callable[Concatenate[S, P], R]) -> Callable[Concatenate[S, P], R]:
    def wrapper(self: S, *args: P.args, **kwargs: P.kwargs) -> R:
        return fn(self, *args, **kwargs)
    return wrapper
```

## 4. Protocols & Structural Subtyping
- **Ports over ABCs**: Define interfaces at the consumer boundary with `typing.Protocol`. Concrete implementations do not inherit from the `Protocol`.
- **Covariance via Properties**: Declare read-only attributes as `@property def attr(self) -> T_co: ...` rather than mutable attributes (`attr: T`), which force invariance.
- **Runtime Checks**: Omit `@runtime_checkable` unless structural `isinstance()` is strictly required (it checks attribute presence only, not signatures).

```python
from __future__ import annotations
from typing import Protocol, TypeVar

T_co = TypeVar("T_co", covariant=True)
ID_contra = TypeVar("ID_contra", contravariant=True)

class Reader(Protocol[ID_contra, T_co]):
    @property
    def source(self) -> str: ...
    async def get(self, id: ID_contra) -> T_co | None: ...
```

## 5. Narrowing, Overloads & Subtyping Discipline
- **`TypeIs` over `TypeGuard`**: Use `typing_extensions.TypeIs` (PEP 742) to narrow *both* `if` and `else` branches; reserve `TypeGuard` for non-subtype narrowing.
- **`@override`, `Self` & `LiteralString`**: Mark overrides with `typing_extensions.override` (PEP 698). Use `typing.LiteralString` (PEP 675) on injection-sensitive surfaces and `@overload` for mode-dependent return types.

```python
from __future__ import annotations
from typing import Literal, LiteralString, overload
from typing_extensions import TypeIs, override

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
- **Descriptors**: Parameterize with `Generic[Owner, Value]` and `@overload` `__get__` to distinguish class access (`None -> Self`) from instance access (`Owner -> Value`).
- **Structured Concurrency**: Use `asyncio.TaskGroup` over `asyncio.gather`, `asyncio.timeout` for deadlines, and `except*` (PEP 654 `ExceptionGroup`) for concurrent error handling.

```python
from __future__ import annotations
import asyncio
from collections.abc import Callable, Coroutine, Iterable
from typing import Generic, Self, TypeVar, overload

Owner = TypeVar("Owner")
Value = TypeVar("Value")
T = TypeVar("T")

class Lazy(Generic[Owner, Value]):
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

async def run_batch(coros: Iterable[Coroutine[object, object, T]], timeout_s: float) -> list[T]:
    try:
        async with asyncio.timeout(timeout_s), asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(c) for c in coros]
        return [t.result() for t in tasks]
    except* TimeoutError as eg:
        raise TimeoutError(f"{len(eg.exceptions)} tasks timed out") from eg
```

## 7. Anti-Patterns to Reject
- Implicit type aliases (`X = int | str`) without `: TypeAlias`.
- Invariant `TypeVar("T")` on read-only generic containers or protocols where `covariant=True` applies.
- `TypeGuard` where `typing_extensions.TypeIs` applies.
- `match` over unions or `Enum` without `case _ as unreachable: assert_never(unreachable)`.
- Mutable attributes in `Protocol` definitions when a read-only `@property` suffices.
- `asyncio.gather(..., return_exceptions=True)` instead of `asyncio.TaskGroup` and `except*`.
- Plain `str` instead of `LiteralString` on raw query or command execution surfaces.
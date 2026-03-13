# Python Coding Style

## Type Hints (CRITICAL)

All public functions MUST have type annotations:
```python
# GOOD
def get_user(user_id: str) -> User | None:
    ...

# BAD
def get_user(user_id):
    ...
```

Use `from __future__ import annotations` for forward references.
Use `Protocol` for structural subtyping, `ABC` for nominal subtyping.

## Immutability (Recommended)

Prefer immutable data structures:
```python
# Pydantic (frozen)
class User(BaseModel):
    model_config = ConfigDict(frozen=True)
    id: str
    name: str

# dataclass (frozen)
@dataclass(frozen=True)
class User:
    id: str
    name: str

# NamedTuple
class User(NamedTuple):
    id: str
    name: str
```

Do not mutate function arguments. Return new objects instead.

## File Organization

- Feature-based directory structure
- 200-400 lines typical, 800 lines maximum per file
- One class per module preferred
- Use `__init__.py` for clean public exports

```
src/
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   ├── repositories/
│   │   │   └── models/
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   └── services/
│   │   └── api/
│   │       ├── routes/
│   │       └── schemas/
│   └── users/
├── core/
│   ├── config/
│   ├── database/
│   └── utils/
└── main.py
```

## Error Handling

- Use typed exceptions, never bare `except:`
- Create custom exception hierarchies for domain errors
- Use `raise ... from e` for chained exceptions

```python
# GOOD
class AuthError(Exception):
    pass

class InvalidCredentials(AuthError):
    pass

try:
    user = await repo.login(email, password)
except DatabaseError as e:
    raise AuthError("Login failed") from e

# BAD
try:
    user = await repo.login(email, password)
except:
    pass
```

## Code Quality Checklist

Before completing any step, verify:
- [ ] Readable and well-named functions/variables
- [ ] Small functions (<50 lines)
- [ ] Small files (<800 lines)
- [ ] No deep nesting (>4 levels)
- [ ] Proper error handling (no bare except)
- [ ] No `print()` in production code (use `logging`)
- [ ] No hardcoded values (use config/env)
- [ ] Type hints on all public functions
- [ ] `ruff format` passes
- [ ] `ruff check` has 0 errors
- [ ] `mypy` passes (if configured)

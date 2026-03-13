# Python Patterns

## Repository Pattern

Use abstract base (Protocol or ABC) with concrete implementation:

```python
# domain/repositories/user_repository.py
from typing import Protocol

class UserRepository(Protocol):
    async def get_by_id(self, user_id: str) -> User | None: ...
    async def create(self, user: User) -> User: ...
    async def delete(self, user_id: str) -> None: ...

# data/repositories/user_repository_impl.py
class UserRepositoryImpl:
    def __init__(self, session: AsyncSession) -> None:
        self._session = session

    async def get_by_id(self, user_id: str) -> User | None:
        result = await self._session.execute(
            select(UserRow).where(UserRow.id == user_id)
        )
        row = result.scalar_one_or_none()
        return User.from_row(row) if row else None
```

## Dependency Injection

### FastAPI
```python
# api/deps.py
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

async def get_session() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_factory() as session:
        yield session

async def get_user_repo(
    session: AsyncSession = Depends(get_session),
) -> UserRepository:
    return UserRepositoryImpl(session)

async def get_user_service(
    repo: UserRepository = Depends(get_user_repo),
) -> UserService:
    return UserService(repo)
```

### Manual (Django / Flask / CLI)
```python
# Constructor injection
class UserService:
    def __init__(self, repo: UserRepository) -> None:
        self._repo = repo
```

## Pydantic Models

Use Pydantic for request/response validation:

```python
from pydantic import BaseModel, EmailStr, Field, ConfigDict

# Request schema
class CreateUserRequest(BaseModel):
    email: EmailStr
    name: str = Field(min_length=1, max_length=100)
    age: int = Field(ge=0, le=150)

# Response schema
class UserResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: str
    email: str
    name: str

# Cross-field validation
from pydantic import model_validator

class DateRangeRequest(BaseModel):
    start_date: date
    end_date: date

    @model_validator(mode="after")
    def check_dates(self) -> "DateRangeRequest":
        if self.end_date < self.start_date:
            raise ValueError("end_date must be after start_date")
        return self
```

## Async Patterns

- Use `async/await` for all I/O-bound operations
- Use `asyncio.gather()` for concurrent independent calls
- Never block the event loop with synchronous I/O

```python
# GOOD: Concurrent fetches
async def get_dashboard(user_id: str) -> Dashboard:
    profile, orders, notifications = await asyncio.gather(
        user_repo.get_profile(user_id),
        order_repo.get_recent(user_id),
        notification_repo.get_unread(user_id),
    )
    return Dashboard(profile=profile, orders=orders, notifications=notifications)

# BAD: Sequential (slow)
async def get_dashboard(user_id: str) -> Dashboard:
    profile = await user_repo.get_profile(user_id)
    orders = await order_repo.get_recent(user_id)
    notifications = await notification_repo.get_unread(user_id)
    ...
```

## Error Handling Pattern

Use typed exceptions for domain errors:

```python
# domain/errors.py
class DomainError(Exception):
    """Base domain error."""

class NotFoundError(DomainError):
    def __init__(self, entity: str, id: str) -> None:
        super().__init__(f"{entity} not found: {id}")
        self.entity = entity
        self.id = id

class ValidationError(DomainError):
    pass

class AuthorizationError(DomainError):
    pass
```

Map domain errors to HTTP responses:

```python
# api/error_handlers.py
@app.exception_handler(NotFoundError)
async def not_found_handler(request, exc: NotFoundError):
    return JSONResponse(status_code=404, content={"detail": str(exc)})

@app.exception_handler(AuthorizationError)
async def auth_handler(request, exc: AuthorizationError):
    return JSONResponse(status_code=403, content={"detail": str(exc)})
```

## SQLAlchemy Patterns

### Session Management
```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker

engine = create_async_engine(settings.database_url)
async_session_factory = async_sessionmaker(engine, expire_on_commit=False)
```

### Model Definition
```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class UserRow(Base):
    __tablename__ = "users"
    id: Mapped[str] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(unique=True, index=True)
    name: Mapped[str]
    created_at: Mapped[datetime] = mapped_column(default=func.now())
```

### Migration (Alembic)
```bash
alembic revision --autogenerate -m "add users table"
alembic upgrade head
```

## Feature Directory Structure

```
features/
├── auth/
│   ├── __init__.py
│   ├── data/
│   │   ├── repositories/
│   │   │   └── auth_repository_impl.py
│   │   └── models/
│   │       └── user_row.py
│   ├── domain/
│   │   ├── entities/
│   │   │   └── user.py
│   │   ├── repositories/
│   │   │   └── auth_repository.py  (Protocol)
│   │   └── services/
│   │       └── auth_service.py
│   └── api/
│       ├── routes/
│       │   └── auth_routes.py
│       ├── schemas/
│       │   └── auth_schemas.py
│       └── deps.py
```

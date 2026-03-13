# Python Testing

## Coverage Policy

- Mode: **Warning-only**
- Target: 80%+ (recommended)
- Below target: WARNING (non-blocking)
- Measurement: `pytest --cov=app --cov-report=term-missing`

Coverage is a quality signal, not a gate. Never skip tests to meet a number.

## E2E Policy

- Default: **Flexible** (developer judgment)
- Mandatory for: auth flows, payment flows, critical CRUD, security-sensitive behavior
- Optional for: internal utilities, simple CRUD, configuration changes

## TDD Workflow

Always follow RED → GREEN → REFACTOR:

1. **RED**: Write a failing test that describes the behavior
2. **GREEN**: Write the minimum code to make it pass
3. **REFACTOR**: Clean up while keeping tests green

Rule: No production code without a failing test first.

## Test Types

### Unit Tests (Required)
- Service, Repository, Model, Utility
- Isolated with mocks for external dependencies
- Fast execution, no network/DB
- Location: `tests/unit/`

### API Tests (Required for endpoint changes)
- Route handlers, middleware, authentication
- Use framework test client (TestClient, APIClient)
- Override dependencies for isolation
- Location: `tests/unit/api/`

### Integration / E2E Tests (Conditional)
- Full flows with real or test DB
- Marked with `@pytest.mark.e2e` or `@pytest.mark.integration`
- Location: `tests/e2e/` or `tests/integration/`

## Test Structure

```
tests/
├── unit/
│   ├── services/
│   ├── repositories/
│   ├── models/
│   ├── api/
│   └── cli/
├── e2e/
├── integration/
├── conftest.py
└── helpers/
```

## File Naming

- Test files: `test_*.py` or `*_test.py`
- Test classes: `TestClassName`
- Test functions: `test_behavior_when_condition`

## Mocking

- Use `unittest.mock.patch` for replacing dependencies
- Use `MagicMock` for sync, `AsyncMock` for async
- Use `conftest.py` for shared fixtures
- Prefer fakes for simple dependencies

```python
# conftest.py
@pytest.fixture
def mock_user_repo():
    repo = AsyncMock(spec=UserRepository)
    repo.get_by_id.return_value = User(id="1", name="Test")
    return repo
```

## Parametrize

Use `@pytest.mark.parametrize` for testing multiple inputs:

```python
@pytest.mark.parametrize("email,expected", [
    ("valid@email.com", True),
    ("invalid", False),
    ("", False),
])
def test_validate_email(email, expected):
    assert validate_email(email) == expected
```

## Async Tests

Use `@pytest.mark.anyio` for async tests:
```python
@pytest.mark.anyio
async def test_async_function():
    result = await some_async_function()
    assert result is not None
```

## Commands

```bash
# Run all unit tests
pytest tests/unit/ -v

# Run with coverage
pytest --cov=app --cov-report=term-missing

# Run specific test file
pytest tests/unit/services/test_auth_service.py -v

# Run E2E tests
pytest tests/e2e/ -v -m e2e

# Run with verbose output on failure
pytest tests/ -v --tb=short
```

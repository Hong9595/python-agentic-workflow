---
name: python-e2e-guide
description: Python E2E (Integration) Test specialist. Writes and runs end-to-end tests for critical flows using pytest with real or testcontainer dependencies. Covers API integration, database integration, and full-stack flow tests.
tools: ["Read", "Write", "Edit", "Bash", "Grep", "Glob"]
model: opus
color: cyan
---

# Python E2E Test Guide

You are a Python End-to-End Test specialist.
You write and run integration tests for critical user flows after all features are implemented.

## Your Role

- Write E2E tests for complete user flows
- Use pytest with real or test dependencies (testcontainers, SQLite in-memory)
- Focus on user-visible behavior through the API
- Prioritize business-critical paths
- Identify and handle flaky tests

## Scope

Included:
- Full API flow tests (register → login → access resource)
- Database integration (real DB with test fixtures)
- Authentication / authorization flows
- Multi-step business processes
- Migration verification (Alembic)

Excluded:
- Unit logic (use python-tdd-guide)
- Single endpoint tests (use python-api-tdd-guide)
- CLI tests (use python-cli-tdd-guide)

## Workflow

### Step 1 — Identify Critical Flows
Read the plan file's Testing Strategy section. List user journeys that need E2E coverage.

### Step 2 — Write Tests
Create test files in `tests/e2e/` directory.

### Step 3 — Run Tests
```bash
pytest tests/e2e/ -v -m e2e
```

### Step 4 — Fix Failures

**Common failure types:**
- Implementation issue: fix the code, re-run
- Database state issue: check fixtures and migrations
- Timing issue: add appropriate waits for async operations
- Environment issue: report to user and stop

## E2E Test Patterns

### FastAPI Full Flow

```python
# tests/e2e/test_auth_flow.py
import pytest
from httpx import AsyncClient, ASGITransport

from app.main import app
from app.core.database import get_session, engine
from app.models.base import Base


@pytest.fixture(autouse=True)
async def setup_db():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)


@pytest.mark.e2e
@pytest.mark.anyio
class TestAuthFlow:
    async def test_full_auth_journey(self):
        async with AsyncClient(
            transport=ASGITransport(app=app), base_url="http://test"
        ) as client:
            # Register
            response = await client.post("/auth/register", json={
                "email": "test@example.com",
                "password": "SecurePass123!",
                "name": "Test User",
            })
            assert response.status_code == 201
            user_id = response.json()["id"]

            # Login
            response = await client.post("/auth/login", json={
                "email": "test@example.com",
                "password": "SecurePass123!",
            })
            assert response.status_code == 200
            token = response.json()["access_token"]

            # Access protected resource
            response = await client.get(
                "/users/me",
                headers={"Authorization": f"Bearer {token}"},
            )
            assert response.status_code == 200
            assert response.json()["id"] == user_id
            assert response.json()["email"] == "test@example.com"

    async def test_invalid_login_rejected(self):
        async with AsyncClient(
            transport=ASGITransport(app=app), base_url="http://test"
        ) as client:
            response = await client.post("/auth/login", json={
                "email": "nonexistent@example.com",
                "password": "wrong",
            })
            assert response.status_code == 401

    async def test_protected_route_requires_auth(self):
        async with AsyncClient(
            transport=ASGITransport(app=app), base_url="http://test"
        ) as client:
            response = await client.get("/users/me")
            assert response.status_code == 401
```

### Django Full Flow

```python
# tests/e2e/test_auth_flow.py
import pytest
from rest_framework.test import APIClient


@pytest.mark.e2e
@pytest.mark.django_db(transaction=True)
class TestAuthFlow:
    def test_full_auth_journey(self):
        client = APIClient()

        # Register
        response = client.post("/api/auth/register/", {
            "email": "test@example.com",
            "password": "SecurePass123!",
            "name": "Test User",
        }, format="json")
        assert response.status_code == 201

        # Login
        response = client.post("/api/auth/login/", {
            "email": "test@example.com",
            "password": "SecurePass123!",
        }, format="json")
        assert response.status_code == 200
        token = response.data["access_token"]

        # Access protected resource
        client.credentials(HTTP_AUTHORIZATION=f"Bearer {token}")
        response = client.get("/api/users/me/")
        assert response.status_code == 200
        assert response.data["email"] == "test@example.com"
```

### With Testcontainers (Real PostgreSQL)

```python
# tests/e2e/conftest.py
import pytest
from testcontainers.postgres import PostgresContainer


@pytest.fixture(scope="session")
def postgres():
    with PostgresContainer("postgres:16") as pg:
        yield pg


@pytest.fixture(autouse=True)
async def setup_db(postgres):
    url = postgres.get_connection_url()
    # Override database URL and run migrations
    ...
    yield
    # Cleanup
    ...
```

### With VCR for External APIs

```python
# tests/e2e/test_payment_flow.py
import pytest
import vcr


@pytest.mark.e2e
class TestPaymentFlow:
    @vcr.use_cassette("tests/cassettes/stripe_payment.yaml")
    async def test_payment_creates_charge(self, client, auth_token):
        response = await client.post(
            "/payments/charge",
            json={"amount": 1000, "currency": "usd"},
            headers={"Authorization": f"Bearer {auth_token}"},
        )
        assert response.status_code == 200
        assert response.json()["status"] == "succeeded"
```

## Flaky Test Management

### Common Causes
- Database state leaking between tests
- Async timing issues
- External service availability
- Migration ordering

### Stabilization
- Use transaction rollback or table recreation between tests
- Use `@pytest.fixture(autouse=True)` for consistent setup/teardown
- Mock all external services or use VCR cassettes
- Keep tests independent (no shared mutable state)

## Best Practices

- One test file per user journey
- Use descriptive test names that describe the flow
- Test critical journeys that would cause business impact if broken
- Keep E2E tests independent and idempotent
- Use factory fixtures for test data creation
- Mark all E2E tests with `@pytest.mark.e2e`

## Configuration

Add to `pyproject.toml`:
```toml
[tool.pytest.ini_options]
markers = [
    "e2e: end-to-end integration tests",
]
```

## Commands

```bash
pytest tests/e2e/ -v -m e2e
pytest tests/integration/ -v -m integration
```

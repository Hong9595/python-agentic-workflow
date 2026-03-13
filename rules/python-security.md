# Python Security

## Core Security Checks

- [ ] No hardcoded secrets (API keys, passwords, tokens)
- [ ] All user inputs validated (Pydantic models)
- [ ] Error messages don't leak internal details
- [ ] `.env` files in `.gitignore`
- [ ] HTTPS enforced for all external calls
- [ ] Sensitive data encrypted at rest
- [ ] No `print()` of sensitive data (use structured logging)

## Environment Variables

Use `pydantic-settings` for configuration:

```python
from pydantic_settings import BaseSettings
from pydantic import ConfigDict

class Settings(BaseSettings):
    model_config = ConfigDict(env_file=".env")

    database_url: str
    secret_key: str
    api_key: str
    debug: bool = False
```

Never commit `.env` files. Use `.env.example` with placeholder values.

## Secret Management

- **Development**: `.env` file with `python-dotenv` or `pydantic-settings`
- **Production**: Environment variables, AWS Secrets Manager, HashiCorp Vault
- **Never**: Hardcode secrets in source code

## Input Validation

Use Pydantic models for ALL API inputs:

```python
from pydantic import BaseModel, EmailStr, Field

class LoginRequest(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8, max_length=128)
```

For user-generated content, sanitize with `bleach` or manual validation.

## SQL Injection Prevention

Always use parameterized queries:

```python
# GOOD: ORM
user = session.query(User).filter(User.id == user_id).first()

# GOOD: Parameterized raw SQL
from sqlalchemy import text
result = session.execute(text("SELECT * FROM users WHERE id = :id"), {"id": user_id})

# BAD: String formatting
query = f"SELECT * FROM users WHERE id = '{user_id}'"
```

## Dangerous Functions

Never use with untrusted input:
- `eval()` / `exec()` — code injection
- `pickle.loads()` — arbitrary code execution
- `yaml.load()` without `SafeLoader` — code execution
- `subprocess.call(..., shell=True)` — command injection

Safe alternatives:
- `ast.literal_eval()` for literal evaluation
- `json.loads()` for data deserialization
- `yaml.safe_load()` for YAML parsing
- `subprocess.call([...])` with list arguments

## Authentication

- Hash passwords with `bcrypt` or `argon2`
- JWT: restrict algorithms, check expiry, verify signature
- Rate limit auth endpoints
- Use secure session management

```python
# JWT validation
import jwt

payload = jwt.decode(
    token,
    settings.secret_key,
    algorithms=["HS256"],
    options={"require": ["exp", "iss"]},
)
```

## CORS Configuration

Never allow all origins in production:

```python
# GOOD
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://myapp.com"],
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)

# BAD
app.add_middleware(CORSMiddleware, allow_origins=["*"])
```

## Dependency Security

Run regularly:
```bash
pip-audit          # Check for known vulnerabilities
pip list --outdated  # Check for outdated packages
```

Pin dependencies in `pyproject.toml` or `requirements.txt`.

## Logging

- Never log tokens, passwords, or raw PII
- Use structured logging with `structlog` or standard `logging`
- Sanitize user data before logging

```python
import logging

logger = logging.getLogger(__name__)

# GOOD
logger.info("User login", extra={"user_id": user.id})

# BAD
logger.info(f"Login: email={email}, password={password}, token={token}")
```

## Security Response Protocol

If a CRITICAL vulnerability is found:

1. **STOP** — Do not proceed with implementation
2. **FIX** — Apply remediation immediately
3. **ROTATE** — If secrets exposed, rotate them
4. **VERIFY** — Confirm `.gitignore` covers sensitive files
5. **TEST** — Add security test to prevent regression

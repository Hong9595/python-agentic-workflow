# python-agentic-workflow

Complete agentic development workflow for Python projects. Plan with deep codebase exploration, implement with TDD (Service/API/CLI), and validate with static analysis, full test suite, and E2E tests.

## Installation

```bash
# From marketplace
/plugin marketplace add Hong9595/python-agentic-workflow

# From local directory
/plugin add ./python-agentic-workflow
```

## Workflow

The plugin provides a 3-stage development workflow:

```
/plan → /execute-phase → /validate
```

### Stage 1: `/plan <feature description>`

Deep codebase exploration + architecture design + implementation planning.

**6 phases:**
1. Discovery — understand requirements
2. Codebase Exploration — launch `code-explorer` agents in parallel
3. Clarifying Questions — resolve ambiguities with user
4. Architecture Design — launch `code-architect` agents, compare approaches
5. Plan Compilation — create detailed implementation plan with step IDs
6. Save & Approve — save `.claude/plans/feature-name.md` + `.run.md`

### Stage 2: `/execute-phase <plan-file-path>`

Autonomous TDD-driven implementation with review gates.

**Per-step loop:**
1. Implementation — TDD (RED → GREEN → REFACTOR) with layer-specific agent
2. Code Review — `code-reviewer` agent (read-only), fix findings
3. Security Review — `security-reviewer` agent (read-only), fix findings
4. Record — write step execution record to `.run.md`
5. Update — mark plan step as complete
6. Loop — continue or pause at session limits

**Max 7 steps per session.** Resume with `/execute-phase <plan-file-path>`.

### Stage 3: `/validate <plan-file-path>`

Final project-wide validation gate.

1. Plan/Run schema validation
2. Static analysis: `ruff check` + `mypy` + `ruff format`
3. Test suite: `pytest --cov`
4. E2E tests: `pytest tests/e2e/ -m e2e`

## Agents

| Agent | Model | Purpose |
|-------|-------|---------|
| `python-tdd-guide` | Sonnet | Service/Domain/Repository/Model TDD |
| `python-api-tdd-guide` | Sonnet | API endpoint TDD (FastAPI/Django/Flask) |
| `python-cli-tdd-guide` | Opus | CLI/Script TDD (Click/Typer/argparse) |
| `python-e2e-guide` | Opus | E2E/Integration tests |
| `code-explorer` | Sonnet | Codebase analysis and feature tracing |
| `code-architect` | Opus | Architecture design and blueprints |
| `code-reviewer` | Opus | Code quality review |
| `security-reviewer` | Opus | Security vulnerability detection |

### Layer → Agent Mapping

| Layer | Keywords | Agent |
|-------|----------|-------|
| Service / Domain | repository, service, model, schema, pydantic | `python-tdd-guide` |
| API / Endpoint | route, endpoint, view, middleware, fastapi, django | `python-api-tdd-guide` |
| CLI / Script | cli, command, typer, click, argparse | `python-cli-tdd-guide` |
| E2E / Integration | e2e, integration, user journey | `python-e2e-guide` |
| Other | config, migration, alembic, settings | `python-tdd-guide` (default) |

## Rules (Optional)

Copy to your project's `.claude/rules/` for project-specific enforcement:

| File | Content |
|------|---------|
| `python-coding-style.md` | PEP 8, type hints, immutability, file organization |
| `python-testing.md` | pytest patterns, coverage policy, TDD workflow |
| `python-patterns.md` | Repository, DI, Pydantic, async, SQLAlchemy patterns |
| `python-security.md` | SQL injection, secrets, JWT, CORS, pip-audit |

## Global Rules (Optional)

Copy to `~/.claude/rules/` for cross-project enforcement:

| File | Content |
|------|---------|
| `git-workflow.md` | Conventional commits, PR workflow |
| `performance.md` | Model selection strategy, context management |

## Hooks

Auto-enforcement hooks in `hooks/python-hooks.json`:

| Trigger | Hook | Action |
|---------|------|--------|
| PostToolUse (Edit/Write) | `ruff format` | Auto-format `.py` files |
| PostToolUse (Edit/Write) | `print() check` | Warn on `print()` in non-test files |
| PreToolUse (Bash) | `.env guard` | Block committing `.env` files |
| PreToolUse (Bash) | `plan/run sync` | Validate step records before commit |
| Stop | `print() audit` | Final check for `print()` in modified files |

## Supported Frameworks

- **Web**: FastAPI, Django, Flask
- **ORM**: SQLAlchemy, Django ORM
- **Testing**: pytest, unittest.mock, httpx
- **CLI**: Click, Typer, argparse
- **Validation**: Pydantic
- **Linting**: ruff, mypy
- **Security**: pip-audit

## Tool Mapping (from Flutter)

| Flutter | Python |
|---------|--------|
| `dart format` | `ruff format` |
| `flutter analyze` | `ruff check` + `mypy` |
| `flutter test` | `pytest` |
| `flutter test --coverage` | `pytest --cov=app` |
| `mocktail` | `unittest.mock` |
| Riverpod | FastAPI Depends / Django DI |
| Widget tests | CLI tests (CliRunner) |
| `integration_test/` | `tests/e2e/` |

## License

MIT

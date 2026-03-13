---
description: Final validation for Python project. Runs static analysis, type checking, full test suite, E2E tests, and coverage measurement. Must pass before marking a feature complete.
argument-hint: Plan file path (required, e.g. .claude/plans/feature-name.md)
---

# Validate

Final validation gate for Python projects.
Run this after the `/execute-phase` loop finishes for the same plan.
On failure, fix and re-run automatically.

## Required Inputs

- `$ARGUMENTS` MUST be a plan file path
- Derive run file path by replacing `.md` with `.run.md`
- If argument is missing, stop and ask for the exact plan path

## Validation Steps

```
Step 0: Plan/Run Context Check (schema + consistency + E2E policy)
Step 1: Static Analysis (ruff check + mypy + ruff format)
Step 2: Full Test Suite (pytest --cov)
Step 3: E2E Tests (tests/e2e/)
         ↓
    All pass → Final Report
    Fail → Fix → Re-run from failed step
```

---

## Step 0 — Validation Context Check

### 0-1. Plan + Run File Presence
- Read plan file (`$ARGUMENTS`) and run file (`.run.md`)
- If run file is missing: FAIL (execution record is required)

### 0-2. Step Record Schema Validation (MANDATORY)

For each completed plan step (`- [x] **Sx: ...**`), run file MUST contain a matching section:
- `## Step Record: Sx`
- Step record headers MUST be single-step format only: `^## Step Record: S[0-9]+$`
- Headers like `## Step Record: S11-S15` or `## Step Record: S11,S12` are invalid and must FAIL

Each matching step record MUST include these fields:
- `- Status:`
- `- Plan File:`
- `- Plan Context Ranges:`
- `- Context Access:`
- `- Implementation Summary:`
- `- Key Files Changed:`
- `- Test Commands:`
- `- Code Review:`
- `- Security Review:`
- `- Review Fix Retest:`
- `- E2E Requirement:`
- `- Carry-Over Issues:`

If any required section or field is missing, FAIL before Step 1.

`Machine-readable field format` validation rule:
- These lines must be exact-value only (no trailing comments/parentheses):
  - `Executed`, `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `Required`, `Result`
- Valid example: `- CRITICAL: 0`
- Invalid example: `- CRITICAL: 0 (1 found and fixed)`

`Context Access` validation rule:
- Validate section presence only
- `Full Plan Read by Agent` is self-reported metadata; do not use its YES/NO value as a hard PASS/FAIL gate

`Status` validation rule:
- For each completed plan step, matching step record must include:
  - `Status: PASS`
- If `Status` is missing or not `PASS`, FAIL before Step 1.

`Code Review` validation rule:
- For each completed step, `Code Review` must include:
  - `Executed: YES`
  - `CRITICAL: 0`
  - `HIGH: 0`
- If `MEDIUM > 0`, `MEDIUM Dispositions` must be present and must not use `Already documented in plan` as justification.
- If any completed step is missing these values, FAIL before Step 1.

`Security Review` validation rule:
- For each completed step, `Security Review` must include:
  - `Executed: YES`
  - `CRITICAL: 0`
  - `HIGH: 0`
- If `MEDIUM > 0`, `MEDIUM Dispositions` must be present and must not use `Already documented in plan` as justification.
- If any completed step is missing these values, FAIL before Step 1.

`Review Fix Retest` validation rule:
- For each completed step, `Review Fix Retest` must include:
  - `Required: YES/NO`
  - `Result: PASS/N/A`
- If `Required: YES`, `Result` must be `PASS`, and `Commands` must be present.
- If `Required: NO`, `Result` must be `N/A`.
- If any completed step violates this rule, FAIL before Step 1.

`E2E Requirement` validation rule:
- For each completed step, `E2E Requirement` must include:
  - `Required: YES/NO`
  - `Result: PASS/FAILED/NOT_RUN/N/A`
- If any completed step is missing these values, FAIL before Step 1.

`Carry-Over Issues` validation rule:
- For each completed step, `Carry-Over Issues` must be either:
  - `None`
  - One or more normalized lines in this format:
    - `[CO-<id>] Severity=<CRITICAL|HIGH|MEDIUM|LOW> Status=<OPEN|RESOLVED> Owner=<owner> Next=<next action>`
- If the section is missing or lines do not match the format above, FAIL before Step 1.

### 0-3. Carry-Over Severity Gate
- Verify there are no carry-over issues with `Severity=CRITICAL|HIGH` and `Status=OPEN` in run records
- If such items exist, FAIL and fix those issues first

### 0-4. Determine E2E Requirement (Single Source of Truth)
Determine E2E mandatory/optional status from plan `Testing Strategy` only:

- If the plan includes at least one E2E journey marked `Required: YES`, E2E is mandatory
- If there is no `Required: YES` journey, E2E is optional

Validation notes:
- `Related Steps` in required journeys must reference existing Step IDs in the plan
- Each completed step (`Sx`) must have an explicit `E2E Decision Gate` entry in the plan `Testing Strategy` (`E2E Required: YES/NO`); missing decision is FAIL
- `.run.md` `E2E Requirement` metadata is informational for requirement derivation, but must not contradict the plan decision for the same step

Record this decision before Step 3.

---

## Step 1 — Static Analysis

### 1-1. Lint Check
```bash
ruff check .
```
- Errors: fix immediately, then re-run
- On fixable issues:
```bash
ruff check --fix .
```

### 1-2. Type Check (if project uses type hints)
```bash
mypy app/ --ignore-missing-imports
```
- Type errors: fix immediately, then re-run
- If mypy is not configured in the project, skip this step with a note

### 1-3. Format Check
```bash
ruff format --check .
```
- On failure, auto-fix:
```bash
ruff format .
```

**Pass criteria: 0 ruff errors, 0 mypy errors (if configured), consistent formatting**

---

## Step 2 — Full Test Suite + Coverage

### 2-1. Run All Tests with Coverage
```bash
pytest tests/ -v --cov=app --cov-report=term-missing -m "not e2e"
```
- On failure: fix the implementation, not the tests
- Re-run until all tests pass

### 2-2. Check Coverage (Warning-Only)
Parse the coverage percentage from pytest-cov output:
```bash
# Coverage is reported automatically by pytest-cov
# Look for the TOTAL line in the coverage report

# Warning-only mode: report coverage without failing Step 2.
# Target: 80%+ (recommended)
# Below target: WARNING only (non-blocking). Continue and improve coverage incrementally.
```

Coverage policy:
- Target: 80%+ (recommended)
- Below target: WARNING only (non-blocking). Continue and improve coverage incrementally.

**Pass criteria: all tests pass + coverage is reported**

---

## Step 3 — E2E Tests

Run existing E2E tests written during `/execute-phase`.
This step does NOT write new tests — it only verifies what was already implemented.
E2E mandatory/optional status is determined in Step 0-4 from plan `Testing Strategy` only.

### 3-0. Check for E2E Tests
Before running, check if `tests/e2e/` or `tests/integration/` exists and contains test files:
```bash
find tests/e2e tests/integration -name 'test_*.py' -type f 2>/dev/null
```
- If E2E is mandatory and output is empty: **FAIL**
- If E2E is not mandatory and output is empty: **WARNING** (continue)
- If output lists files: proceed to 3-1

### 3-1. Run E2E Tests
```bash
pytest tests/e2e/ -v -m e2e
```

### 3-2. Run Integration Tests (if present)
```bash
pytest tests/integration/ -v -m integration
```

### 3-3. Failure Analysis

**Fix by failure type:**
- Implementation issue: fix the code, then re-run
- Database/migration issue: check fixtures and Alembic migrations
- Environment issue: report to user and stop

**Pass criteria:**
- If E2E is mandatory: E2E tests must exist and pass
- If E2E is optional: E2E tests pass when present, or WARNING when absent

---

## Auto-Fix Loop

On failure at any step:

```
Detect failure
  → Analyze root cause
  → Fix (implementation or missing tests)
  → Re-run from the failed step
  → Pass → move to next step
```

If a failure cannot be fixed after 3 attempts, report to the user and stop.
Never bypass or suppress failures.

---

## Final Report

Output after validation:

```
Python Validation Report
─────────────────────────
Step 1: Static Analysis
  ruff check         PASS  0 errors
  mypy               PASS  0 errors
  ruff format        PASS  consistent

Step 2: Full Test Suite
  pytest             PASS  142 passed, 0 failed
  coverage           PASS  87% (target: 80%)

Step 3: E2E Tests
  tests/e2e/         PASS  5 passed, 0 failed

─────────────────────────
Result: PASS
```

On optional E2E with no tests:
```
Step 3: E2E Tests
  tests/e2e/         WARNING  no tests found

Result: PASS (with warnings)
```

On mandatory E2E missing:
```
Result: FAIL
Reason: Step 3 — E2E required by plan Testing Strategy, but no test files found in tests/e2e/
Action needed: add E2E tests for required journeys and re-run `/validate <plan-file-path>`
```

On coverage below target (warning-only):
```
Step 2: Full Test Suite
  pytest             PASS     142 passed, 0 failed
  coverage           WARNING  72% (target: 80%, non-blocking)

Result: PASS (with warnings)
```

---

## Completion Criteria

- [ ] Step 0: plan/run consistency verified, no OPEN CRITICAL/HIGH carry-over
- [ ] Step 0: step record schema valid for all completed steps
- [ ] Step 0: each completed plan step has `Step Record Status=PASS`
- [ ] Step 0: Code Review pass criteria satisfied (Executed=YES, CRITICAL=0, HIGH=0)
- [ ] Step 0: Security Review pass criteria satisfied (Executed=YES, CRITICAL=0, HIGH=0)
- [ ] Step 0: Review Fix Retest rule satisfied (`Required/Result/Commands`)
- [ ] Step 0: E2E Requirement format rule satisfied (`Required/Result`)
- [ ] Step 0: E2E mandatory/optional status decided from plan testing strategy only
- [ ] Step 1: 0 errors, consistent formatting
- [ ] Step 2: all tests pass, coverage reported (warning-only below target)
- [ ] Step 3: E2E policy satisfied (mandatory => tests exist+pass, optional => pass or warning)
- [ ] Final report: PASS

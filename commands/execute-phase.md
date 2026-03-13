---
description: Execute remaining plan steps in an autonomous loop with strict context handoff, TDD implementation, review gates, and run-file synchronization.
argument-hint: Plan file path (required, e.g. .claude/plans/feature-name.md)
---

# Execute Phase

Runs an autonomous loop for all unchecked plan steps (`Sx`) from the given plan file.
For each step, run: Implementation → Code Review → Security Review → Step Execution Record update → Plan checkbox update.

## Required Inputs

- `$ARGUMENTS` MUST be a plan file path
- Do NOT auto-select the most recent plan file
- If no plan path is provided, stop and ask the user for the exact path

## Canonical Context Policy

- Canonical sources of truth are only:
  - Plan file (`$ARGUMENTS`)
  - Run file (`.run.md`)
- Do not rely on chat memory as authoritative context.
- If memory conflicts with file contents, file contents win.

## Session Bootstrap

1. Set plan file: `$ARGUMENTS`
2. Set run file path by replacing `.md` with `.run.md` (same directory)
3. If run file does not exist, create it with metadata and empty `Step Records` section
4. Validate step format: unchecked/completed steps must use `- [ ] **S<number>: ...**` or `- [x] **S<number>: ...**`
5. Read latest step record in run file (if present)
6. If prior records contain carry-over issues with `Severity=CRITICAL|HIGH` and `Status=OPEN`, stop and resolve those first
7. Initialize limits:
   - `MAX_STAGE_RETRY=3` (implementation/review/security per step)
   - `MAX_STEPS_PER_SESSION=7` (pause and resume to protect context budget)

## Layer → Agent Mapping

| Layer | Keywords | Agent |
|-------|----------|-------|
| Service / Domain | repository, service, usecase, model, mapper, entity, schema, validator, dataclass, pydantic | `python-tdd-guide` |
| API / Endpoint | route, endpoint, view, viewset, handler, middleware, dependency, serializer, fastapi, django, flask | `python-api-tdd-guide` |
| CLI / Script | cli, command, script, typer, click, argparse, console, entry_point | `python-cli-tdd-guide` |
| E2E / Integration | e2e, integration, user journey, flow test | `python-e2e-guide` |
| Other | config, setup, dependency, migration, alembic, celery, settings | `python-tdd-guide` (default) |

If the step matches no keywords above, default to `python-tdd-guide`. If the layer is still ambiguous (e.g. overlapping keywords), ask the user to clarify before proceeding.

## Step Context Package for Agent Invocation (MANDATORY)

Before invoking an implementation agent for each `Sx`, build a context package from raw plan/run content:

- `Architecture Decision Record` raw excerpt
- `Design Proposal` raw excerpts:
  - `High-Level Architecture`
  - `Data Models`
  - `API Contracts` and `Integration Points` if relevant
- Current step (`Sx`) raw excerpt
- Dependency step records from `.run.md` (raw excerpts for related `Sx`)
- Testing Strategy excerpts relevant to the current step

The context package MUST include:

- Plan path
- Run path
- Current Step ID (`Sx`)
- Exact line ranges for each raw excerpt
- Dependency Step IDs included in this package

If any item above is missing, do not invoke the implementation agent.

The implementation agent MUST be told:

- Use the context package excerpts as first reference
- If any detail is missing or ambiguous, read the full plan file directly via `Plan path` before coding
- Use related `.run.md` step records as carry-over context

## Autonomous Execution Loop

Repeat the sequence below until no unchecked steps remain, or a stop condition is met.

### Step 0 — Pre-Step Guards

Before each step:

1. Re-read plan file raw text
2. Read latest run record first
3. Verify no carry-over issues with `Severity=CRITICAL|HIGH` and `Status=OPEN`
4. Select first unchecked step (`Sx`)
5. Compatibility guard: trace affected existing service/API dependencies and state-transition rules (especially re-entry/branching); if a new design is chosen, record explicit justification and regression-safe mapping before implementation
6. E2E plan gate: do not re-judge E2E necessity here; enforce the plan `Testing Strategy` decision for `Sx` (`E2E Required: YES/NO`). If `Sx` has no explicit decision, stop and update the plan before implementation

### Step 1 — Implementation

Invoke the selected agent to implement the step with the mandatory context package.

**For Service/Domain, API, CLI, and Other layers** — use TDD:
- Write a failing test → run `pytest` → confirm FAIL (RED)
- Write minimal implementation → run `pytest` → confirm PASS (GREEN)
- Refactor → run `pytest` → confirm still PASS (REFACTOR)

**For E2E/Integration layer** — write and run E2E tests against already-implemented features:
- Identify critical user flows from the plan
- Write integration tests in `tests/e2e/`
- Run `pytest tests/e2e/ -v -m e2e` → confirm PASS

Retry policy:

- On failure, orchestrator fixes and re-runs this stage
- Maximum retries: `MAX_STAGE_RETRY`
- If still failing: write a `Status: BLOCKED` step record and stop the loop

### Step 2 — Code Review

Invoke the `code-reviewer` agent on all changed files.
The reviewer will report issues but cannot modify code (read-only tools).
After receiving the review report, **you** (the orchestrator) must fix the issues directly.

Step 2 pass criteria (MANDATORY):
- `code-reviewer` is executed and recorded as `Executed: YES`
- `Code Review` summary reports `CRITICAL: 0` and `HIGH: 0`
- If `Code Review` reports `MEDIUM > 0`, `MEDIUM Dispositions` must be recorded in the step record
- If code was changed during review fixes:
  - Re-run relevant tests
  - Record `Review Fix Retest` as `Required: YES`, `Result: PASS`, and include `Commands` (combined with Step 3)
- If no code was changed during review fixes:
  - Keep current `Review Fix Retest` value (do not downgrade `YES` to `NO`)

Handling guidance:
- MEDIUM issues: fix or accept with independent technical justification
- `"Already documented in plan"` is NOT a valid justification
- Valid examples: `"framework middleware guarantees X"`, `"Pydantic validation prevents this state"`
- Record each MEDIUM disposition in the step record
- LOW issues: record only

Record review findings in the current step record (`.run.md`).

Retry policy:

- Maximum retries: `MAX_STAGE_RETRY`
- If Step 2 pass criteria is not met after retries: write `Status: BLOCKED` and stop

### Step 3 — Security Review

Invoke the `security-reviewer` agent on all changed files.

The `security-reviewer` is read-only. It reports findings but does not modify files.
After receiving the security report, **you** (the orchestrator) must fix issues directly:

Step 3 pass criteria (MANDATORY):
- `security-reviewer` is executed and recorded as `Executed: YES`
- `Security Review` summary reports `CRITICAL: 0` and `HIGH: 0`
- If `Security Review` reports `MEDIUM > 0`, `MEDIUM Dispositions` must be recorded in the step record
- If code was changed during security fixes:
  - Re-run relevant tests
  - Record `Review Fix Retest` as `Required: YES`, `Result: PASS`, and include `Commands` (combined with Step 2)
- If no code was changed during security fixes:
  - Keep current `Review Fix Retest` value (do not downgrade `YES` to `NO`)

Handling guidance:
- MEDIUM issues: fix or accept with independent technical justification
- `"Already documented in plan"` is NOT a valid justification
- Valid examples: `"framework middleware guarantees X"`, `"Pydantic validation prevents this state"`
- Record each MEDIUM disposition in the step record
- LOW issues: record only

Record execution status and findings in the current step record (`.run.md`).

Retry policy:

- Maximum retries: `MAX_STAGE_RETRY`
- If Step 3 pass criteria is not met after retries: write `Status: BLOCKED` and stop

### Step 4 — Write Step Execution Record (.run.md)

Append/update the current step record before checking the plan checkbox:

```markdown
## Step Record: Sx
- Status: PASS | BLOCKED
- Plan File: `.claude/plans/feature-name.md`
- Plan Context Ranges:
  - Architecture Decision Record: `Lx-Ly`
  - Data Models: `Lx-Ly`
  - Current Step: `Lx-Ly`
  - Dependency Records: `S1,S2`
- Context Access:
  - Excerpts Used: YES
  - Full Plan Read by Agent: YES/NO
- Implementation Summary: [what was implemented]
- Key Files Changed:
  - `path/to/file.py`
- Test Commands:
  - `pytest tests/unit/... -v` => PASS/FAIL (short output summary)
- Code Review:
  - Executed: YES/NO
  - Reviewed Files:
    - `path/to/file.py`
  - CRITICAL: 0
  - HIGH: 0
  - MEDIUM: 0
  - MEDIUM Dispositions:
    - `"[MEDIUM] issue title"` -> FIX: [what changed]
    - `"[MEDIUM] issue title"` -> ACCEPT: [independent technical justification]
  - LOW: 0
  - Findings Summary: [summary]
- Security Review:
  - Executed: YES/NO
  - Reviewed Files:
    - `path/to/file.py`
  - CRITICAL: 0
  - HIGH: 0
  - MEDIUM: 0
  - MEDIUM Dispositions:
    - `"[MEDIUM] issue title"` -> FIX: [what changed]
    - `"[MEDIUM] issue title"` -> ACCEPT: [independent technical justification]
  - LOW: 0
  - Findings Summary: [summary]
- Review Fix Retest:
  - Required: YES/NO
  - Result: PASS/N/A
  - Commands: [required when Required: YES]
- E2E Requirement:
  - Required: YES/NO
  - Evidence: [Testing Strategy lines]
  - Result: PASS/FAILED/NOT_RUN/N/A
- Carry-Over Issues:
  - None
```

Rules:

- Step record header MUST use one Step ID only: `## Step Record: Sx` (ranges/groups like `S11-S15` or `S11,S12` are invalid)
- Machine-readable lines MUST be exact-value format with no suffix text:
  - `Executed`, `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `Required`, `Result`
  - Valid: `- CRITICAL: 0` / Invalid: `- CRITICAL: 0 (1 found and fixed)`
- Put explanatory text in `Findings Summary` or `Implementation Summary`, not in machine-readable lines
- Do not mark plan step complete if step record is missing
- Do not mark plan step complete if current step record `Status` is not `PASS`
- Do not mark plan step complete if any carry-over issue has `Severity=CRITICAL|HIGH` and `Status=OPEN`
- Do not mark plan step complete if `Code Review` has `Executed: NO`
- Do not mark plan step complete if `Code Review` has `CRITICAL > 0` or `HIGH > 0`
- Do not mark plan step complete if `Code Review` has `MEDIUM > 0` and `MEDIUM Dispositions` is missing
- Do not mark plan step complete if `Security Review` has `Executed: NO`
- Do not mark plan step complete if `Security Review` has `CRITICAL > 0` or `HIGH > 0`
- Do not mark plan step complete if `Security Review` has `MEDIUM > 0` and `MEDIUM Dispositions` is missing
- Do not mark plan step complete if `Review Fix Retest` has `Required: YES` and `Result` is not `PASS`
- `Review Fix Retest` reflects the combined result of Step 2 and Step 3:
  - If either step changed code, record `Required: YES`
  - Never overwrite `Required: YES` with `Required: NO`
- Carry-over issue lines MUST use this normalized format:
  - `[CO-<id>] Severity=<CRITICAL|HIGH|MEDIUM|LOW> Status=<OPEN|RESOLVED> Owner=<owner> Next=<next action>`
- If carry-over issues exist, replace `None` with one or more normalized lines.

### Step 5 — Update Plan File

Mark the completed step only after Step 4 passes:
```
- [ ] **Sx: Step description**   →   - [x] **Sx: Step description**
```

### Step 6 — Loop Control

- If unchecked steps remain:
  - If processed steps in this session reached `MAX_STEPS_PER_SESSION`, pause and ask user to re-run `/execute-phase <plan-file-path>` to resume
  - If context budget is near limit, pause and ask user to re-run `/execute-phase <plan-file-path>` to resume
  - Otherwise, return to Step 0
- If no unchecked steps remain: proceed to completion handoff

## Stop Conditions

Stop immediately when one of the following is true:

- All steps are completed
- Carry-over issue exists with `Severity=CRITICAL|HIGH` and `Status=OPEN`
- Same stage fails more than `MAX_STAGE_RETRY`
- Session/context budget limit reached

## Completion Criteria

- [ ] For each completed `Sx`, implementation/review/security gates passed
- [ ] For each completed `Sx`, Review Fix Retest rule satisfied (`Required/Result/Commands`)
- [ ] For each completed `Sx`, step execution record written in `.run.md`
- [ ] For each completed `Sx`, plan checkbox updated
- [ ] No carry-over issue with `Severity=CRITICAL|HIGH` and `Status=OPEN`
- [ ] If paused due limits, clear resume guidance provided

## Completion Handoff

- If all steps are complete: run `/validate <plan-file-path>` for final project validation
- If paused/stopped: re-run `/execute-phase <plan-file-path>` after resolving blocker

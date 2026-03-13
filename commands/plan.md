---
description: High-quality implementation planning with deep codebase exploration, multi-perspective architecture design, and comprehensive plan output. Saves plan to file for use in separate implementation session.
argument-hint: Feature or change description
---

# Implementation Planning

You are helping a developer create a comprehensive, high-quality implementation plan. Follow a systematic approach: understand the codebase deeply, identify and ask about all underspecified details, design and compare architectures, then produce a detailed plan document.

This command produces planning artifacts only (`.md` plan + `.run.md` execution template). No implementation. The plan will be used in a separate session.

## Core Principles

- **Ask clarifying questions**: Identify all ambiguities, edge cases, and underspecified behaviors. Ask specific, concrete questions rather than making assumptions. Wait for user answers before proceeding. Ask questions early (after understanding the codebase, before designing architecture).
- **Understand before planning**: Read and comprehend existing code patterns first
- **Read files identified by agents**: When launching agents, ask them to return lists of the most important files to read. After agents complete, read those files to build detailed context before proceeding.
- **Simple and elegant**: Prioritize readable, maintainable, architecturally sound designs
- **Use TodoWrite**: Track all progress throughout
- **Be Specific**: Use exact file paths, function names, variable names
- **Consider Edge Cases**: Think about error scenarios, null values, empty states
- **Minimize Changes**: Prefer extending existing code over rewriting
- **Reuse-first, not reuse-only**: Trace existing service/API and dependency chains first; choose a new design only when stability/simplicity/extensibility gains are explicitly justified
- **Maintain Patterns**: Follow existing project conventions
- **Enable Testing**: Structure changes to be easily testable
- **Think Incrementally**: Each step should be verifiable
- **Document Decisions**: Explain why, not just what

---

## Phase 1: Discovery

**Goal**: Understand what needs to be built

Initial request: $ARGUMENTS

**Actions**:
1. Create todo list with all phases
2. If feature unclear, ask user for:
   - What problem are they solving?
   - What should the feature do?
   - Any constraints or requirements?
3. Identify success criteria
4. List assumptions and constraints
5. Summarize understanding and confirm with user

---

## Phase 2: Codebase Exploration

**Goal**: Understand relevant existing code and patterns at both high and low levels

**Actions**:
1. Launch 2-3 `code-explorer` agents in parallel. Each agent should:
   - Trace through the code comprehensively and focus on getting a comprehensive understanding of abstractions, architecture and flow of control
   - Target a different aspect of the codebase (eg. similar features, high level understanding, architectural understanding, user experience, etc)
   - Include a list of 5-10 key files to read

   **Example agent prompts**:
   - "Find features similar to [feature] and trace through their implementation comprehensively"
   - "Map the architecture and abstractions for [feature area], tracing through the code comprehensively"
   - "Analyze the current implementation of [existing feature/area], tracing through the code comprehensively"
   - "Identify testing approaches, patterns, or extension points relevant to [feature]"

2. Once the agents return, please read all files identified by agents to build deep understanding
3. Present comprehensive summary of findings and patterns discovered

---

## Phase 3: Clarifying Questions

**Goal**: Fill in gaps and resolve all ambiguities before designing

**CRITICAL**: This is one of the most important phases. DO NOT SKIP.

**Actions**:
1. Review the codebase findings and original feature request
2. Identify underspecified aspects: edge cases, error handling, integration points, scope boundaries, design preferences, backward compatibility, performance needs
3. Identify non-functional requirements: performance, security, scalability
4. **Present all questions to the user in a clear, organized list**
5. **Wait for answers before proceeding to architecture design**

If the user says "whatever you think is best", provide your recommendation and get explicit confirmation.

---

## Phase 4: Architecture Design

**Goal**: Design multiple implementation approaches with different trade-offs

**Actions**:
1. Launch 2-3 `code-architect` agents in parallel with different focuses: minimal changes (smallest change, maximum reuse), clean architecture (maintainability, elegant abstractions), or pragmatic balance (speed + quality)
2. Review all approaches and form your opinion on which fits best for this specific task (consider: small fix vs large feature, urgency, complexity, team context)
3. For each approach, evaluate against these architectural principles:
   - **Modularity**: Single responsibility, high cohesion, low coupling, clear interfaces
   - **Scalability**: Horizontal scaling, stateless design, efficient queries, caching
   - **Maintainability**: Clear organization, consistent patterns, easy to test
   - **Security**: Defense in depth, least privilege, input validation, secure by default
   - **Performance**: Efficient algorithms, minimal network requests, appropriate caching
4. Present to user: brief summary of each approach, trade-offs comparison, **your recommendation with reasoning**, concrete implementation differences
5. **Ask user which approach they prefer**

### Trade-Off Documentation

For each significant design decision in the chosen approach, document:
- **Pros**: Benefits and advantages
- **Cons**: Drawbacks and limitations
- **Alternatives**: Other options considered
- **Decision**: Final choice and rationale

---

## Phase 5: Plan Compilation

**Goal**: Produce a comprehensive, actionable implementation plan document

**Actions**:
1. Compile all findings from Phase 1-4 into a single plan document
2. Use the plan format below
3. Ensure every step has explicit Step ID (`S1`, `S2`, ...), specific file paths, and concrete actions
4. Order implementation steps by these principles:
   - Prioritize by dependencies (blocked tasks last)
   - Group related changes together (same layer/module)
   - Minimize context switching (don't jump between layers)
   - Enable incremental testing (each phase should be verifiable)
5. Include testing strategy and risk assessment
6. Verify completeness against the System Design Checklist at the end

### Plan Output Format

```markdown
# Implementation Plan: [Feature Name]

## Overview
[2-3 sentence summary of what will be built and why]

## Requirements
### Functional Requirements
- [Requirement 1]
- [Requirement 2]

### Non-Functional Requirements
- Performance: [targets]
- Security: [requirements]
- Scalability: [needs]

## Architecture Decision Record

### Context
[What problem needs to be solved]

### Decision
[Chosen approach and rationale]

### Consequences
#### Positive
- [Benefit 1]
- [Benefit 2]

#### Negative
- [Drawback 1]
- [Drawback 2]

### Alternatives Considered
- **[Alternative 1]**: [Why not chosen]
- **[Alternative 2]**: [Why not chosen]

## Design Proposal

### High-Level Architecture
[ASCII diagram or description of component relationships]
[Component A] → [Component B] → [Component C]

### Data Models
- [Model/Table name]: [fields and types]
- [Model/Table name]: [fields and types]

### API Contracts
- `[METHOD] [endpoint]` → Request: [shape] / Response: [shape]
- `[METHOD] [endpoint]` → Request: [shape] / Response: [shape]

### Integration Points
- [External service/library]: [how it connects, protocol, auth]

## Key Files & Patterns (from exploration)
- `path/to/file.py:line` — [pattern/role description]
- `path/to/file.py:line` — [pattern/role description]

## Implementation Steps

### Phase 1: [Phase Name]
- [ ] **S1: [Step Name]** (File: `path/to/file.py`)
   - Action: Specific action to take
   - Why: Reason for this step
   - Dependencies: None / Requires `Sx`
   - Complexity: Low/Medium/High
   - Risk: Low/Medium/High
   - Details: [interfaces, function signatures, data structures]
   - Validation: [exact commands/checks for this step]

- [ ] **S2: [Step Name]** (File: `path/to/file.py`)
   ...

### Phase 2: [Phase Name]
...

## Data Flow
[Entry point] → [Component A] → [Component B] → [Output]
- Step 1: [description of data transformation]
- Step 2: [description of data transformation]

## Testing Strategy
- Unit tests: [specific files and functions to test]
- API tests: [specific endpoints to test]
- E2E tests:
  - [Journey name] (Required: YES/NO, Related Steps: `Sx, Sy`)
  - [Journey name] (Required: YES/NO, Related Steps: `Sz`)
- E2E Decision Gate (MANDATORY, per step):
  - `Sx -> E2E Required: YES`
  - `Sx -> E2E Required: NO (Regression Coverage: tests/unit/test_file.py::<test case>)`
  - If `NO` has no concrete regression coverage evidence, treat it as `YES`.

Rule:
- `Related Steps` must reference existing Step IDs.

## Risks & Mitigations
- **Risk**: [Description]
  - Likelihood: Low/Medium/High
  - Impact: Low/Medium/High
  - Mitigation: [How to address]

## Red Flags to Watch
- Large functions (>50 lines)
- Deep nesting (>4 levels)
- Duplicated code
- Missing error handling
- Hardcoded values
- Performance bottlenecks

## Success Criteria
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] All tests pass
- [ ] No regression in existing functionality

## User Decisions Made
- Q: [Question asked in Phase 3] → A: [User's answer]
- Q: [Question asked in Phase 4] → A: [User's chosen approach]
```

Execution tracking metadata belongs in `.claude/plans/[feature-name].run.md`, not in the plan body.

### System Design Checklist (verify before saving)

After writing the plan, verify completeness against this checklist:

#### Functional Requirements
- [ ] User stories or feature description documented
- [ ] API contracts defined (endpoints, request/response shapes)
- [ ] Data models specified (tables, fields, types, relationships)
- [ ] UI/UX flows mapped (if applicable)

#### Non-Functional Requirements
- [ ] Performance targets defined (latency, throughput)
- [ ] Scalability requirements specified
- [ ] Security requirements identified
- [ ] Availability targets set (if applicable)

#### Technical Design
- [ ] Architecture diagram or description created
- [ ] Component responsibilities defined
- [ ] Data flow documented
- [ ] Integration points identified
- [ ] Error handling strategy defined
- [ ] Testing strategy planned

#### Operations (if applicable)
- [ ] Deployment strategy defined
- [ ] Monitoring and alerting planned
- [ ] Backup and recovery strategy
- [ ] Rollback plan documented

---

## Phase 6: Save & Approve

**Goal**: Save plan to file and get user approval

**Actions**:
1. Save the plan document to `.claude/plans/[feature-name].md`
2. Create execution tracking file `.claude/plans/[feature-name].run.md` with this starter template:
   ```markdown
   # Execution Record: [Feature Name]

   ## Metadata
   - Plan File: `.claude/plans/[feature-name].md`
   - Plan Version: v1
   - Created At: YYYY-MM-DD HH:MM

   ## Global Carry-Over
   - None

   ## Step Records
   <!-- Append one block per step using Step IDs from the plan -->
   ```
3. Present a brief summary of the plan to the user
4. **Ask user to review and approve the plan**
5. If user requests changes, update plan and run template, then re-save
6. Once approved, remind user: "This plan is ready. Start execution with `/execute-phase <plan-file-path>`."

---

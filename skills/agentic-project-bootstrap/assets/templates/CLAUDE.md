# Project Agent Workflow

This file defines the required delivery pipeline for any agent working on this repository, including Codex, Claude, and future compatible agents.

## 1. Operating Rule

Do not treat feature work as isolated coding tasks. Every non-trivial task must be grounded against the product plan in `docs/`.

Before implementation, the agent must identify:

- the relevant PRD requirement in `docs/prd.md`
- the relevant milestone in `docs/milestones/`
- the relevant parity row in `docs/parity-matrix.md`
- the protocol or architecture implications in `docs/protocol.md` or `docs/architecture-decisions/`

If any of those references do not exist and the task is non-trivial, the agent must add or update the missing planning artifact before implementing the feature.

## 2. Required Task Pipeline

Follow this pipeline for every feature, refactor, or bug fix that affects behavior.

### Step 1: Ground the task

- Read the relevant PRD sections.
- Identify whether the task belongs to an existing milestone.
- Identify whether the task changes parity status or creates a deliberate deviation.
- Identify whether the task changes protocol, persistence, runtime traits, permissions, or interface contracts.

### Step 2: Update planning artifacts first when needed

Before implementation, update docs if the task introduces new scope:

- add or revise milestone acceptance criteria in `docs/milestones/`
- add or revise parity rows in `docs/parity-matrix.md`
- add or revise protocol notes in `docs/protocol.md`
- add an ADR in `docs/architecture-decisions/` for any top-level architectural change

If the work does not fit an existing milestone, create a new milestone document before coding.

### Step 3: Write tests first

Use test-driven development for feature work:

- write failing unit tests first based on the requested behavior
- add integration tests when the task crosses process, protocol, IPC, network, or persistence boundaries
- do not implement the feature until the intended failing tests exist

The tests should define the contract, not merely confirm the implementation after the fact.

### Step 4: Implement the smallest correct change

- implement only the behavior required by the tests and relevant milestone
- preserve system boundaries
- do not bypass approval, protocol, or persistence rules for convenience
- avoid introducing top-level architecture changes without updating docs first

### Step 5: Verify fully

Before considering the task complete:

- all newly added tests must pass
- all previously relevant tests must still pass
- parity and milestone docs must reflect the new state
- any deliberate deviations must be documented

## 3. How To Find What To Work On Next

Agents should determine the next task in this order:

1. Open milestone docs in `docs/milestones/`.
2. Pick the earliest milestone with incomplete acceptance criteria.
3. Within that milestone, choose the smallest missing requirement that unlocks later work.
4. Cross-check the PRD checklist in `docs/prd.md`.
5. Cross-check parity gaps in `docs/parity-matrix.md`.

Priority rules:

- first prioritize incomplete milestone acceptance criteria
- then prioritize architecture-enabling work
- then prioritize parity gaps that unblock core workflows
- defer polish unless it closes a milestone exit condition

## 4. When A New Milestone Is Required

Create a new milestone document if:

- the feature does not fit the existing milestone list
- the work introduces a new capability cluster large enough to need separate acceptance criteria
- the work changes delivery order in a meaningful way

Each new milestone file must include:

- objective
- scope
- acceptance criteria
- exit condition

## 5. TDD Rules

The default implementation workflow is red -> green -> refactor.

### Red

- write a failing test for the requested behavior
- confirm it fails for the right reason

### Green

- implement the minimum necessary code to make the test pass

### Refactor

- clean up naming, boundaries, and duplication
- keep all tests green

## 6. Test Requirements By Change Type

### Runtime logic

- require unit tests for state transitions, queueing, permissions, and session behavior

### Protocol changes

- require serialization and compatibility tests
- require integration coverage if request/response or stream semantics change

### Persistence changes

- require tests for reads, writes, migration behavior, and failure handling

### Jobs and scheduling

- require trigger, retry, status, and cancellation tests

### UI-only work

- require component or route tests when logic changes
- require integration coverage when UI behavior depends on backend or daemon state transitions

## 7. Done Criteria For Any Task

A task is not complete until all of the following are true:

- planning artifacts are aligned
- tests were written first for new behavior
- the new tests pass
- the relevant existing tests pass
- milestone and parity status are updated
- any architectural deviations are documented

## 8. Anti-Drift Rules

- Do not add new top-level runtime concepts without updating the PRD.
- Do not change protocol wire shapes silently.
- Do not mark work complete if tests were added only after implementation.
- Do not ship parity-affecting behavior without updating `docs/parity-matrix.md`.
- Do not skip milestone updates for capability work.

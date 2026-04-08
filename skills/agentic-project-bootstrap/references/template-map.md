# Template Map

Use this file to decide which templates to apply and how to customize them.

## Core Files

- `assets/templates/docs/prd.md`
  - Use when the repo lacks a current product requirements baseline.
  - Replace feature examples with the project's real workflows and constraints.
- `assets/templates/docs/milestones/01-foundation.md`
  - Use for the first milestone and duplicate it for later milestones.
  - Rename the file with an ordered prefix that reflects delivery order.
- `assets/templates/docs/parity-matrix.md`
  - Use when the project needs comparison against an incumbent app, previous version, or explicit workflow target.
  - If no external parity target exists, reinterpret it as a gap matrix against the PRD.
- `assets/templates/docs/protocol.md`
  - Use when the repository has cross-layer contracts, persistence rules, IPC, APIs, events, jobs, or approval boundaries.
- `assets/templates/docs/architecture-decisions/0001-agentic-delivery-pipeline.md`
  - Use when the docs-first/tests-first workflow is itself a durable architectural commitment.

## Agent Files

- `assets/templates/AGENTS.md`
  - Treat as canonical workflow policy.
  - Replace every path with the repo's real planning paths.
- `assets/templates/CLAUDE.md`
  - Keep it aligned with `AGENTS.md`.
  - Allow only wording differences needed for Claude-specific execution, never policy drift.

## Customization Rules

- Prefer adaptation over verbatim copying.
- Preserve existing file names if the repo already has equivalent artifacts.
- Keep milestone names short and outcome-based.
- Keep parity rows testable and decision-oriented.
- Keep protocol notes concrete enough that future agents can infer change impact without guessing.

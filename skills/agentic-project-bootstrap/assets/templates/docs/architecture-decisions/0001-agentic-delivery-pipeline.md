# ADR 0001: Agentic Delivery Pipeline

## Status

Accepted

## Context

This repository needs an explicit delivery workflow so future agent work stays aligned with product planning, milestone order, protocol boundaries, and tests.

## Decision

Adopt a docs-first, tests-first workflow enforced by repository-level agent instructions.

The workflow requires:

- grounding non-trivial work in the PRD, milestones, parity tracking, and protocol notes
- updating planning artifacts before implementation when scope changes
- writing failing tests first for new behavior
- implementing the smallest correct change
- verifying new and relevant existing tests before marking work complete

## Consequences

- project planning artifacts become part of the implementation contract
- future architectural drift becomes easier to detect
- agents cannot treat feature work as isolated patches

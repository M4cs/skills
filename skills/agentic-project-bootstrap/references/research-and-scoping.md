# Research And Scoping

Use this checklist before generating docs for a fresh project.

## Evidence To Gather

- Repository structure and top-level apps, packages, or services
- Existing docs, README files, issue trackers, or roadmap notes
- Runtime boundaries such as frontend, backend, daemon, worker, CLI, or shared libraries
- Persistence boundaries such as databases, local storage, files, caches, or sync engines
- Protocol boundaries such as API calls, IPC, events, queues, or serialized artifacts
- Quality signals such as tests, CI workflows, lint commands, and release automation

## Discovery Questions

Use only the questions needed for the current repo.

- What user problem does this project solve?
- Who is the primary user or operator?
- What are the core workflows that must exist before the project is considered useful?
- What existing implementation already constrains the product direction?
- What external system, incumbent product, or prior version creates parity expectations?
- Which boundaries are safety-critical or expensive to change later?
- Which missing docs would most likely cause future agents to drift?

## Output Shape

Turn the evidence into:

- a short product framing for `docs/prd.md`
- a milestone sequence that unlocks delivery in order
- a parity or gap-tracking matrix when comparison matters
- a protocol contract for the project's critical boundaries
- ADRs only for durable architectural choices

## Red Flags

Stop and clarify before finalizing docs when:

- the repo appears to contain multiple unrelated products
- the runtime boundaries are unclear enough that protocol ownership cannot be described
- there is no credible basis for milestone sequencing
- the user wants a workflow that contradicts the actual codebase or delivery constraints

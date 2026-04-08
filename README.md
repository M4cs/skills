# Personal Skills

A collection of reusable skills for AI coding agents (Claude Code, Codex, and others). Each skill provides structured workflows, runtime policies, or project scaffolding that can be installed into an agent's environment.

## Skills

### [Agentic Project Bootstrap](skills/agentic-project-bootstrap/)

Scaffold a docs-first, test-first delivery foundation for any repository. This skill walks an agent through:

- **Repository triage** — inspect layout, docs, and existing planning artifacts
- **Planning surface** — generate or update a PRD, milestones, parity matrix, protocol docs, and architecture decision records
- **Agent instructions** — produce `AGENTS.md` and `CLAUDE.md` files that enforce the docs-first workflow going forward

Ideal for greenfield projects or under-documented repos that need structure before feature work begins.

```
skills/agentic-project-bootstrap/
├── SKILL.md                  # Workflow definition
├── references/               # Discovery questions and template guidance
└── assets/templates/         # PRD, milestone, protocol, ADR, and agent instruction templates
```

### [Compressoor](skills/compressoor/)

A runtime policy and context-compression toolset that reduces token overhead without sacrificing clarity. Two parts:

1. **Runtime policy** — tool-first execution with no pre-tool chatter, no mid-loop narration, and short professional output. Installed via session hooks for Codex or as a Claude Code plugin.
2. **Packing tools** — scripts for compressing durable context (handoffs, memory notes, review findings) into compact formats that save 35-46% of prompt tokens on average.

Available as a Codex plugin, Claude Code plugin, or standalone install.

```
skills/compressoor/
├── skills/compressoor/       # SKILL.md, policy files, scripts, and protocol
├── plugins/compressoor/      # Codex plugin
├── benchmarks/               # Token-savings benchmarks
└── tests/                    # Test suite
```

## Installation

Each skill has its own installation method — see the individual skill directories for details.

**Compressoor** supports multiple install paths:

```bash
# Claude Code plugin
claude plugin marketplace add M4cs/compressoor
claude plugin install compressoor@compressoor

# Codex / standalone
python3 skills/compressoor/skills/compressoor/scripts/install_codex_compressoor.py --force
```

**Agentic Project Bootstrap** is used by pointing an agent at the skill directory and invoking its workflow against a target repo.

## License

See individual skill directories for license information.

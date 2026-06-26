# CLAUDE.md — thin adapter for Claude Code

> All shared context lives in the single source of truth. This file only routes Claude Code to it.

Read and follow **`AGENTS.md`** (repo root) for every convention, **`.agents/constitution.md`** for
the immutable law, and **`.agents/protocols/`** for automation mechanics. Token discipline:
`.agents/protocols/token-budget.md`.

## How to run
- **Full pipeline (autonomous):** run the `/orchestrate "<feature>"` command. The main session acts
  as the Orchestrator (Boss) per `.agents/roles/orchestrator.md` and delegates the sub-agents in
  `.claude/agents/` via the Task tool.
- **Manual single role:** run `/ba`, `/design`, `/sa`, `/dev`, `/review`, or `/test`.

## Sub-agents & MCP
- Sub-agents live in `.claude/agents/*` — each just points to `.agents/roles/<role>.md`.
- MCP servers are in `.mcp.json` (figma, opendesign, filesystem) — same set as every other tool.

Nothing project-specific is duplicated here; editing the pipeline means editing `.agents/`, not this file.

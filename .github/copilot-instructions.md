# Copilot Instructions

> **Thin adapter for GitHub Copilot.** All shared context lives in the single source of truth: `AGENTS.md`.

Read and follow **`AGENTS.md`** at the repo root for every convention: the file-based handoff pipeline,
handoff format, traceability IDs (US/MOD/FN/TC), tech stack (React+TS / Node+TS), and the MCP list.

## Available Agents

**Start here**: Use `/orchestrator` to run the full 13-step pipeline automatically.

When a chat mode is selected, follow the matching role file in `.agents/roles/`:

- **orchestrator** — Drives 13-step pipeline end-to-end (planning + delegation + launch)
- **ba** — Business Analyst (requirements + user stories)
- **design** — Product/UX Designer (UI/UX spec + design tokens)
- **sa** — Solution Architect (HLD, LLD, system design)
- **dev** — Software Engineer (code generation + builds)
- **reviewer** — Gate keeper (quality gates at steps 3, 6, 11)
- **test** — QA/Test Engineer (test cases + real test execution)

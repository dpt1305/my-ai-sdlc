# AI-SDLC End-to-End Pipeline — multi-tool, Orchestrator-driven

An automated software-development pipeline: a human writes the **requirement**, an **Orchestrator
(Boss)** drives the remaining 13 steps through sub-agents (BA, Design, SA, Dev, Reviewer, Test) with
auto-resolve, self-fixing quality gates, and BACK-TO-PLAN. Same definitions run on **GitHub Copilot,
OpenAI Codex, Claude Code, and opencode** — no per-tool rewrites.

> See **`ARCHITECTURE.md`** for the flow diagrams and how the Markdown files drive everything.

## Philosophy

> Humans define the requirement. AI executes the rest of the SDLC.

Human-in-the-loop is **only Phase 1** (BA writes PRD + user stories; step-3 approval gate). From
Phase 2 on, the Orchestrator runs autonomously — it never waits for a human.

## 13-step pipeline (5 phases)

```
HUMAN: docs/input/requirement.md
   │  ORCHESTRATOR drives:
1 BA(PRD) → 2 BA(stories) → 3 Review[GATE]                ← Phase 1 REQUIREMENTS (human-in-the-loop)
4 Design ∥ 5 SA(HLD) → 6 Review[GATE]                     ← Phase 2 DESIGN
7 SA(LLD) → 8 Test(cases) → 9 SA(tasks)                   ← Phase 3 DETAIL
10 Dev(code)[BUILD GATE] → 11 Review[GATE] → 12 Test      ← Phase 4 IMPLEMENT
   12 PASS→13 | FAIL→BACK-TO-PLAN→7 (≤3 cycles)
13 Launch (build + deploy + browser)                       ← Phase 5 LAUNCH
```

## Layout — SSOT + thin adapters

```
docs/input/requirement.md          ⭐ MAIN HUMAN-AUTHORED FILE (+ technical_architecture.md)
.agents/constitution.md            ⭐ Immutable law (5 principles + automation contract)
.agents/roles/                     orchestrator · reviewer · ba · design · sa · dev · test
.agents/protocols/                 orchestration · gates · auto-resolve · back-to-plan · step-result · token-budget
.agents/templates/ · .agents/mcp/  pipeline-context.yaml · boss.log.md · MCP server list
AGENTS.md  ·  ARCHITECTURE.md       Pipeline map (open standard) · flow diagrams
─ adapters (thin, point to SSOT) ─
.github/ + .vscode/mcp.json         GitHub Copilot
.codex/                             OpenAI Codex
CLAUDE.md + .claude/ + .mcp.json    Claude Code
opencode.json                       opencode
docs/output/                        pipeline-context.yaml · boss.log.md · reports/  (generated at run)
docs/1-requirements · 2-design · 3-architecture · src · tests   ← artifacts
```

## Run it (any tool — pick one)

First, fill `docs/input/requirement.md` + `technical_architecture.md`. Then set the OpenDesign MCP
package and enable Figma Dev Mode MCP. Then:

| Tool                    | Command                                                                                                                          |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| GitHub Copilot (VSCode) | open repo → select a chat mode, or run `/orchestrator`, `/orchestrate`, `/ba`, `/design`, `/sa`, `/dev`, `/reviewer`, or `/test` |
| OpenAI Codex            | copy `.codex/config.toml`→`~/.codex/config.toml`, `.codex/prompts/*`→`~/.codex/prompts/`, run `/orchestrate "<feature>"`         |
| Claude Code             | open repo → `/orchestrate "<feature>"`                                                                                           |
| opencode                | open repo → run the `orchestrator` agent with the feature                                                                        |

Manual single-role mode exists everywhere too (BA/Design/SA/Dev/Reviewer/Test) if you want to step in. In GitHub Copilot, use `/ba`, `/design`, `/sa`, `/dev`, `/reviewer`, or `/test`.

## Automation mechanisms (`.agents/protocols/`)

| Mechanism           | File               | Effect                                                    |
| ------------------- | ------------------ | --------------------------------------------------------- |
| Orchestration       | `orchestration.md` | Boss runs 13 steps, delegation format, parallelization    |
| Auto-resolve        | `auto-resolve.md`  | Ambiguity → optimal assumption + log, no human            |
| Gates               | `gates.md`         | Review/Build/Test gates, retry ≤5                         |
| BACK-TO-PLAN        | `back-to-plan.md`  | Test fail → return to step 7, ≤3 cycles                   |
| STEP-RESULT + state | `step-result.md`   | Standard handoff + `pipeline-context.yaml`                |
| Token budget        | `token-budget.md`  | Read-by-reference, lazy-load, emit-don't-echo, cite-by-ID |

## Add a new tool — zero rework

The persona/logic lives once in `.agents/`. To onboard any future tool: add **one thin adapter** that
(a) loads `AGENTS.md` + `.agents/`, and (b) declares the 3 MCP servers from `.agents/mcp/servers.md`.
**Never edit `.agents/`.** Drop in, run.

## Reuse on a new project

Keep all of `.agents/` unchanged. Edit only `docs/input/requirement.md`,
`docs/input/technical_architecture.md`, and the _Product Scope_ section of `.agents/constitution.md`.
Then run the Orchestrator.

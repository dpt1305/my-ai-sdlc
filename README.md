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
   │
   ▼
ORCHESTRATOR (Sonnet 4.6) — PLANNING PHASE:
   ├─ Analyze feature scope
   ├─ Identify parallelization (e.g., step 4 ∥ step 5)
   ├─ Plan auto-resolve assumptions
   └─ Write PLAN to boss.log.md
   │
   ▼ [HUMAN-CONFIRM GATE after step 3]
   │
DELEGATION PHASE (GPT-5.4 mini agents — cost-optimized):
1 BA(PRD) → 2 BA(stories) → 3 Review[GATE]                ← Phase 1 REQUIREMENTS
4 Design ∥ 5 SA(HLD) → 6 Review[GATE]                     ← Phase 2 DESIGN
7 SA(LLD) → 8 Test(cases) → 9 SA(tasks)                   ← Phase 3 DETAIL
10 Dev(code)[BUILD GATE] → 11 Review[GATE] → 12 Test      ← Phase 4 IMPLEMENT
   12 PASS→13 | FAIL→BACK-TO-PLAN→7 (≤3 cycles)
13 Launch (Boss: build + deploy + browser)                ← Phase 5 LAUNCH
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

| Tool                    | Command                                                                                 |
| ----------------------- | --------------------------------------------------------------------------------------- |
| GitHub Copilot (VSCode) | `/orchestrator build a real-time chat app` or `/orchestrate` (uses last requirement.md) |
| Claude Code             | `/orchestrator build a real-time chat app` (planning + delegation, cost-optimized)      |
| OpenAI Codex            | `/orchestrate "<feature>"` (Codex adapts the delegation chain)                          |
| opencode                | run the `orchestrator` agent with the feature description                               |

**New: Planning phase** — The `/orchestrator` command now starts with a **planning step** (Sonnet 4.6)
that analyzes your requirement, identifies parallelization opportunities, and logs assumptions. Then
it delegates to cost-optimized sub-agents (GPT-5.4 mini) for specification, design, architecture, code,
and testing. All decisions are logged in `docs/output/boss.log.md`.

Manual single-role mode (BA/Design/SA/Dev/Reviewer/Test) is available on all platforms if you need
to step in at any phase.

## Automation mechanisms (`.agents/protocols/`)

| Mechanism           | File               | Effect                                                    |
| ------------------- | ------------------ | --------------------------------------------------------- |
| Orchestration       | `orchestration.md` | Boss runs 13 steps, delegation format, parallelization    |
| Auto-resolve        | `auto-resolve.md`  | Ambiguity → optimal assumption + log, no human            |
| Gates               | `gates.md`         | Review/Build/Test gates, retry ≤5                         |
| BACK-TO-PLAN        | `back-to-plan.md`  | Test fail → return to step 7, ≤3 cycles                   |
| STEP-RESULT + state | `step-result.md`   | Standard handoff + `pipeline-context.yaml`                |
| Token budget        | `token-budget.md`  | Read-by-reference, lazy-load, emit-don't-echo, cite-by-ID |

## Model allocation — cost optimized

- **Orchestrator (Steps 0 & 13)**: Claude Sonnet 4.6 — high reasoning for planning, gate logic, BACK-TO-PLAN decisions.
- **All sub-agents (Steps 1–12)**: GPT-5.4 mini — sufficient for spec/design/code generation; 70% cost savings vs. Sonnet.

This split gives you premium orchestration where it matters most (planning & recovery) and economical execution for routine tasks (generation & review).

## Add a new tool — zero rework

The persona/logic lives once in `.agents/`. To onboard any future tool: add **one thin adapter** that
(a) loads `AGENTS.md` + `.agents/`, and (b) declares the 3 MCP servers from `.agents/mcp/servers.md`.
**Never edit `.agents/`.** Drop in, run.

## Reuse on a new project

Keep all of `.agents/` unchanged. Edit only `docs/input/requirement.md`,
`docs/input/technical_architecture.md`, and the _Product Scope_ section of `.agents/constitution.md`.
Then run the Orchestrator.

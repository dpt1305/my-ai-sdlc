# Architecture — how the Markdown files drive the pipeline

This kit is **prompt-as-code**: Markdown files ARE the program. A single tool-neutral source of truth
(`.agents/` + `AGENTS.md` + `constitution.md`) defines everything; every AI tool reads it through a
thin adapter. This doc shows (1) how files connect, (2) the runtime flow, and (3) the multi-tool model.

## 1. Core idea in one paragraph

A human writes `docs/input/requirement.md`. The BA hardens it with **GitHub SpecKit (SDD)** into a
`spec.md` single source of truth (specify → clarify), which the Reviewer checks and **a human must
explicitly confirm** (the one mandatory pause). Then one **Orchestrator (Boss)** drives the
**13-step pipeline**, delegating six sub-agents (BA, Design, SA, Dev, Reviewer, Test). Agents never
talk to each other or hold state in memory — they **hand off through files**: each writes artifacts +
a compact `STEP-RESULT`, and Boss records paths in `pipeline-context.yaml` and decisions in
`boss.log.md`. Quality **gates** auto-retry (≤5), the Test agent runs **functional + security** suites,
test/security failure triggers **BACK-TO-PLAN** (≤3), and ambiguity is **auto-resolved** — so Phase 2–5
run with no human. Token use stays low: read context-by-reference, lazy-load protocols, emit not echo.

## 2. File-flow diagram (who reads / writes what)

```mermaid
flowchart TB
    subgraph SSOT["SSOT — tool-neutral (edit here only)"]
        AG[AGENTS.md]
        CON[.agents/constitution.md]
        ROLES[".agents/roles/*.md<br/>orchestrator·ba·design·sa·dev·reviewer·test"]
        PROT[".agents/protocols/*.md<br/>orchestration·gates·auto-resolve·back-to-plan·step-result·token-budget"]
        MCP[.agents/mcp/servers.md]
    end

    subgraph ADAPT["Adapters — thin, per tool (just point to SSOT)"]
        CP[".github/ (Copilot)"]
        CX[".codex/ (Codex)"]
        CL["CLAUDE.md + .claude/ (Claude Code)"]
        OC["opencode.json (opencode)"]
    end

    subgraph STATE["Runtime state (generated)"]
        PC[docs/output/pipeline-context.yaml]
        LOG[docs/output/boss.log.md]
        REP[docs/output/reports/NN-*.md]
    end

    subgraph ART["Artifacts (deliverables)"]
        R1[docs/1-requirements]
        R2[docs/2-design]
        R3[docs/3-architecture]
        SRC[src/]
        TST[tests/]
    end

    HUMAN([Human]) -->|writes| REQ[docs/input/requirement.md]
    ADAPT -->|load| AG & CON & ROLES & PROT
    AG --- CON --- ROLES --- PROT --- MCP

    ROLES -->|persona| BOSS{{Orchestrator}}
    REQ --> BOSS
    BOSS -->|delegate| SUBS[[Sub-agents]]
    SUBS -->|read paths| PC
    SUBS -->|write| ART
    SUBS -->|STEP-RESULT| BOSS
    BOSS -->|update| PC & LOG & REP
```

## 3. Execution flow (13 steps, gates, recovery)

```mermaid
flowchart LR
    H([Human: requirement.md]) --> S1

    subgraph P1["Phase 1 · REQUIREMENTS (human-in-the-loop · SpecKit)"]
        S1[1 BA specify→spec.md] --> S2[2 BA clarify→stories] --> G3{3 Review}
    end
    G3 -->|REJECTED ×≤5| S2
    G3 -->|APPROVED| HC{{★ HUMAN-CONFIRM<br/>mandatory pause ★}}
    HC -->|change| S2
    HC -->|confirm| P2

    subgraph P2["Phase 2 · DESIGN (autonomous)"]
        S4[4 Design UI/UX] --- S5[5 SA HLD]
        S4 --> G6{6 Review}
        S5 --> G6
    end
    G6 -->|REJECTED ×≤5| S5
    G6 -->|APPROVED| P3

    subgraph P3["Phase 3 · DETAIL"]
        S7[7 SA LLD] --> S8[8 Test cases: functional+security] --> S9[9 SA tasks]
    end
    S9 --> P4

    subgraph P4["Phase 4 · IMPLEMENT"]
        S10[10 Dev code] -->|build ×≤5| G11{11 Review}
        G11 -->|REJECTED ×≤5| S10
        G11 --> S12{12 Test run<br/>functional+security}
    end
    S12 -->|FAIL / security blocker: BACK-TO-PLAN ×≤3| S7
    S12 -->|PASS| S13[13 Launch: build+deploy+browser]
    S13 --> DONE([App running])
```

## 4. One delegation cycle (sequence)

```mermaid
sequenceDiagram
    participant B as Orchestrator
    participant C as pipeline-context.yaml
    participant A as Sub-agent
    participant F as Artifacts + report
    B->>C: read state (paths + metrics)
    B->>A: delegate (role, step, read-first, task)
    A->>C: read upstream paths (not bodies)
    A->>F: write artifact + report
    A-->>B: STEP-RESULT (status, artifacts, verdict)
    B->>C: update paths/metrics
    B->>B: apply gate (retry / back-to-plan / advance)
```

## 5. Multi-tool model — add a tool, never edit `.agents/`

The persona/logic lives once in `.agents/`. Each tool gets a thin adapter that only *points* there.

| Tool | Entry to run | Adapter files | MCP config | Reads SSOT via |
|------|--------------|---------------|------------|----------------|
| GitHub Copilot | pick **Orchestrator** chat mode | `.github/chatmodes/*`, `copilot-instructions.md` | `.vscode/mcp.json` | "read AGENTS.md + role" |
| OpenAI Codex | `/orchestrate "<feature>"` | `.codex/prompts/*` | `~/.codex/config.toml` | prompt → role file |
| Claude Code | `/orchestrate "<feature>"` | `CLAUDE.md`, `.claude/agents/*`, `.claude/commands/*` | `.mcp.json` | command/subagent → role file |
| opencode | run `orchestrator` agent | `opencode.json` | `opencode.json` `mcp` | `{file:.agents/roles/*}` + `instructions` |

**To onboard a new tool:** add one adapter that (a) loads `AGENTS.md` + `.agents/`, (b) declares the 3
MCP servers from `.agents/mcp/servers.md`. Do **not** touch `.agents/`. The kit is drop-in: clone →
fill `docs/input/` → run the orchestrator.

## 6. Token efficiency (`.agents/protocols/token-budget.md`)

Read-by-reference (start from `pipeline-context.yaml`, open bodies only when needed) · lazy-load
protocols (a gate file only at its gate) · emit-don't-echo (artifacts to disk, compact STEP-RESULT) ·
cite-by-ID (`US-/MOD-/FN-/TC-`) · terse reports · fresh small context per sub-agent task.
Effectiveness guardrails keep acceptance criteria, API contracts, and failing-test details in full.

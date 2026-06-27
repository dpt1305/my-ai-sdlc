# AGENTS.md — AI-SDLC End-to-End Pipeline (13 steps, Orchestrator-driven)

> Open standard (agents.md). Read natively by OpenAI Codex, Cursor, VSCode Copilot. This is the
> shared context + pipeline map. Roles live in `.agents/roles/`; immutable law in
> `.agents/constitution.md`; automation in `.agents/protocols/`.

## Philosophy: humans define, AI executes end-to-end

Humans work mostly in **Phase 1 (requirement + user stories)**. From **Phase 2 on, an Orchestrator
(Boss) drives every step** — self-running, self-fixing, self-recovering, no human wait. See
`constitution.md` for the automation contract; `protocols/token-budget.md` for token discipline.

```
        ┌─────────────────────────────────────────────────────────┐
HUMAN → │ docs/input/requirement.md  (+ constitution, tech-arch)  │
        └───────────────┬─────────────────────────────────────────┘
                        ▼
            ORCHESTRATOR (.agents/roles/orchestrator.md)
        drives 13 steps · delegates sub-agents · runs gates · BACK-TO-PLAN
```

## Sub-agents (delegated by the Orchestrator)

| Group         | Agent               | File                                  |
| ------------- | ------------------- | ------------------------------------- |
| Generation    | BA, Design, SA, Dev | `.agents/roles/{ba,design,sa,dev}.md` |
| Review (gate) | Reviewer            | `.agents/roles/reviewer.md`           |
| QA            | Test                | `.agents/roles/test.md`               |
| Orchestration | Orchestrator (Boss) | `.agents/roles/orchestrator.md`       |

## 13-step pipeline — 5 phases

| #   | Phase          | Agent        | Work                                                     | Output                                                    | Gate                              |
| --- | -------------- | ------------ | -------------------------------------------------------- | --------------------------------------------------------- | --------------------------------- |
| 0   | 0·PLANNING     | Orchestrator | Read requirement + create plan                           | `docs/output/pipeline-context.yaml`, `boss.log.md` (PLAN) |                                   |
| 1   | 1·REQUIREMENTS | BA           | SpecKit **specify** → spec + PRD                         | `docs/1-requirements/spec.md`, `PRD.md`                   |                                   |
| 2   | 1·REQUIREMENTS | BA           | SpecKit **clarify** + user stories _(human-in-the-loop)_ | `user-stories.md`                                         |                                   |
| 3   | 1·REQUIREMENTS | Reviewer     | Review requirements vs spec                              | report                                                    | **GATE ×5**                       |
| —   | 1·REQUIREMENTS | **Human**    | **Confirm requirements (MANDATORY)**                     | go/no-go                                                  | **HUMAN GATE — Boss pauses**      |
| 4   | 2·DESIGN       | Design       | UI/UX spec (Figma/OpenDesign)                            | `docs/2-design/`                                          |                                   |
| 5   | 2·DESIGN       | SA           | System diagram + HLD                                     | `docs/3-architecture/`                                    |                                   |
| 6   | 2·DESIGN       | Reviewer     | Review design + architecture                             | report                                                    | **GATE ×5**                       |
| 7   | 3·DETAIL       | SA           | LLD per function                                         | `docs/3-architecture/lld/`                                |                                   |
| 8   | 3·DETAIL       | Test         | Generate test cases from acceptance criteria             | `tests/cases/`                                            |                                   |
| 9   | 3·DETAIL       | SA           | Task decomposition                                       | `docs/3-architecture/tasks.md`                            |                                   |
| 10  | 4·IMPLEMENT    | Dev          | Write code + build                                       | `src/`                                                    | **BUILD GATE ×5**                 |
| 11  | 4·IMPLEMENT    | Reviewer     | Review code                                              | report                                                    | **GATE ×5**                       |
| 12  | 4·IMPLEMENT    | Test         | Run real tests (**functional + security**)               | `tests/report/`                                           | PASS→13 / FAIL→**BACK-TO-PLAN→7** |
| 13  | 5·LAUNCH       | Orchestrator | Build BE+FE → deploy → open browser                      | running app                                               |                                   |

**Human touchpoints:** steps 1–2 (BA authoring) and the **mandatory Human-Confirm gate after step 3**.
After confirmation, steps 4–13 are fully autonomous.

## Automation mechanisms (`.agents/protocols/`)

- **orchestration.md** — Boss runs 13 steps, delegation format, parallelization, state I/O.
- **auto-resolve.md** — `[NEEDS CLARIFICATION]` → optimal assumption + log, no human (Phase 2–5).
- **gates.md** — Human-Confirm (after step 3) + review/build/test/report gates, retry ≤5.
- **back-to-plan.md** — test fail (step 12) → return to step 7, ≤3 cycles.
- **step-result.md** — handoff contract + `pipeline-context.yaml`.
- **token-budget.md** — read-by-reference, lazy-load, emit-don't-echo, cite-by-ID.

## Frameworks (`.agents/frameworks/`)

- **speckit.md** — GitHub SpecKit (SDD): spec-as-truth raises requirement quality in Phase 1.

## State & handoff (file-based)

- `docs/output/pipeline-context.yaml` — shared state; Boss creates at step 0, updates each step.
- `docs/output/boss.log.md` — decision log (timestamped).
- `docs/output/reports/NN-*.md` — per-step report (gate condition).
  Sub-agents read `pipeline-context.yaml` at startup → no re-reading large sources.

## Model allocation (right model for right job) — cost-optimized

| Work                                  | Agent        | Model             | Rationale                                                       |
| ------------------------------------- | ------------ | ----------------- | --------------------------------------------------------------- |
| Planning & Orchestration (Step 0, 13) | Orchestrator | Claude Sonnet 4.6 | High reasoning for planning, gate logic, BACK-TO-PLAN decisions |
| Spec generation (Steps 1–2)           | BA           | GPT-5.4 mini      | Doc synthesis, sufficient quality for generation                |
| Design (Step 4)                       | Design       | GPT-5.4 mini      | UI/UX spec generation, lower reasoning overhead                 |
| Architecture (Steps 5, 7, 9)          | SA           | GPT-5.4 mini      | HLD/LLD/tasks generation, spec-driven                           |
| Gate reviews (Steps 3, 6, 11)         | Reviewer     | GPT-5.4 mini      | Checklist-based review (sufficient), cost-effective             |
| Test generation (Step 8)              | Test         | GPT-5.4 mini      | Test case generation from acceptance criteria                   |
| Code generation (Step 10)             | Dev          | GPT-5.4 mini      | Code generation + build execution                               |
| Test execution (Step 12)              | Test         | GPT-5.4 mini      | Real test runs + PASS/FAIL reporting                            |

## IDs & stack

`US-` story · `MOD-` module · `FN-` function · `TC-` test case. Stack: React+TS / Node+TS;
Vitest + Playwright; Mermaid. See `ARCHITECTURE.md` for the file-flow diagram.

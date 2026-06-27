# Quick Start — Using the `/orchestrator` Command

## What is the Orchestrator?

The Orchestrator (Boss) is an AI-driven project manager that automates all 13 steps of your SDLC:
from requirements through design, architecture, code, testing, and deployment. It uses **Claude Sonnet 4.6** for planning & orchestration (high-value decisions) and **GPT-4 mini** for routine tasks (70% cheaper).

## How to use it

### 1. Set up your requirement

Create or edit `docs/input/requirement.md`:

```markdown
# Feature: Real-Time Chat App

**User need**: Team members need a lightweight chat app for instant collaboration.

**Acceptance criteria**:

- Users can send/receive messages in real-time
- Messages persist to a database
- Auto-login with email verification
- Mobile-friendly UI
```

Also fill `docs/input/technical_architecture.md` with your tech stack (React+TS, Node.js, etc.).

### 2. Run the Orchestrator

```
/orchestrator build a real-time chat app
```

or

```
/orchestrator build it
```

### 3. What happens

**Phase 0: PLANNING (Orchestrator — Sonnet 4.6)**

- Analyzes your requirement
- Creates `docs/output/pipeline-context.yaml` (shared state)
- Creates `docs/output/boss.log.md` (decision log)
- Writes a PLAN block describing:
  - Which 13 steps apply
  - Parallelization (e.g., "Design & HLD can run in parallel")
  - Auto-resolve assumptions

**Phase 1–2: REQUIREMENTS & DESIGN (GPT-4 mini agents)**

- BA writes PRD + user stories (steps 1–2)
- Reviewer gates them (step 3)
- **HUMAN-CONFIRM GATE**: You must approve before proceeding
- Design creates UI spec + SA creates system architecture (steps 4–5 in parallel)
- Reviewer gates design (step 6)

**Phase 3–4: DETAIL & IMPLEMENT (GPT-4 mini agents)**

- SA writes LLD + Test generates test cases + SA decomposes tasks (steps 7–9)
- Dev writes code + builds (step 10, passes BUILD GATE)
- Reviewer reviews code (step 11)
- Test runs functional + security tests (step 12)
  - PASS → Launch
  - FAIL → Auto BACK-TO-PLAN (retry up to 3 times)

**Phase 5: LAUNCH (Orchestrator — Sonnet 4.6)**

- Boss builds BE+FE
- Deploys (docker/local)
- Opens browser with running app
- Logs final summary in `boss.log.md`

### 4. Outputs

Everything is saved to `docs/output/`:

```
docs/output/
├── pipeline-context.yaml       ← shared state (all agents read this)
├── boss.log.md                 ← decision log (timestamped)
└── reports/
    ├── 1-ba-spec.md            ← step reports
    ├── 3-reviewer-gate.md
    ├── 10-dev-build.md
    └── 13-launch.md
```

Artifacts are saved in their respective folders:

- `docs/1-requirements/` — spec, PRD, user stories
- `docs/2-design/` — UI/UX spec, design tokens
- `docs/3-architecture/` — HLD, LLD, tasks
- `src/` — generated code
- `tests/` — test cases + reports

### 5. Cost savings

| Agent                               | Model      | Cost                                  |
| ----------------------------------- | ---------- | ------------------------------------- |
| Orchestrator                        | Sonnet 4.6 | High (2 uses only: planning + launch) |
| BA, Design, SA, Dev, Reviewer, Test | GPT-4 mini | 70% cheaper                           |

**Real example**: Building a feature costs ~20–30 min with Sonnet 4.6 (planning + launch) + 5–10 min with GPT-4 mini (all other steps) = **optimal cost-to-quality ratio**.

### 6. If something breaks

- **Reviewer rejects a gate** → Orchestrator auto-fixes and retries (≤5 attempts)
- **Tests fail** → Auto BACK-TO-PLAN (go back to step 7, fix design/code, retry, up to 3 cycles)
- **Ambiguity in Phase 2–5** → Auto-resolve (make optimal assumption + log it)
- **You want to step in** → Use `/ba`, `/design`, `/sa`, `/dev`, `/reviewer`, or `/test` for manual control

## Next steps

1. Fill `docs/input/requirement.md` with your feature
2. Run `/orchestrator build your-feature-name`
3. Watch `docs/output/boss.log.md` for real-time progress
4. When prompted, **confirm requirements** (the mandatory human gate)
5. Sit back — phases 2–5 run autonomously
6. Open the running app when launch completes

---

**More info**: Read [AGENTS.md](../AGENTS.md), [constitution.md](../.agents/constitution.md), and role files in `.agents/roles/`.

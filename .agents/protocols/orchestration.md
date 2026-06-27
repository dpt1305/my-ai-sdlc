# Protocol: Orchestration — how Boss runs 13 steps

> Applies to the **Orchestrator** (`.agents/roles/orchestrator.md`). Sub-agents never call each
> other; only Boss orchestrates.

## Run lifecycle

1. **Step 0 — Detect mode**: read `pipeline-context.yaml` and `docs/1-requirements/`.
   - Absent → **CREATE mode**; feature exists → **UPDATE mode**.
   - **COPY templates** (NEVER EDIT `.agents/templates/*`):
     - Copy `.agents/templates/pipeline-context.yaml` → `docs/output/pipeline-context.yaml`
     - Copy `.agents/templates/boss.log.md` → `docs/output/boss.log.md`
   - **EDIT THE COPIES** (not templates):
     - Customize `docs/output/pipeline-context.yaml` with feature ID, modules, tech stack
     - Customize `docs/output/boss.log.md` with PLAN block for this feature
   - **Rationale**: Each feature needs isolated state; templates stay pristine for future features.
2. **Run steps 1→13** per the `AGENTS.md` table. For each step:
   1. Delegate a sub-agent via the **Delegation Format** (below).
   2. Receive a **STEP-RESULT block** (`protocols/step-result.md`).
   3. Append to `boss.log.md` (`[PROCESSING]/[COMPLETE]/[ISSUE]/[AUTO-RESOLVE]/[BACK-TO-PLAN]`).
   4. Update `pipeline-context.yaml` (artifact paths + metrics + verdict).
   5. If the step has a gate → apply `protocols/gates.md`.
   - **After step 3 → apply the Human-Confirm gate (`gates.md §1b`): PAUSE for human `confirm`
     before step 4.** This is the only permitted pause.
3. **Step 13 — Launch**: Boss builds BE+FE, deploys, opens browser. Not done until the app runs.

## Delegation Format (Boss → sub-agent)
```
role: <ba|design|sa|dev|reviewer|test>
step: <1..13>
feature-id: <NNN-feature-name>
mode: autonomous
language: English
pipeline-context: docs/output/pipeline-context.yaml
task: <short description>
read-first: [constitution.md, <only the upstream artifacts this step needs>]
review-target: <reviewer only: artifact + checklist>
```

## Parallelization
- Step 4 (Design) ∥ Step 5 (SA HLD) read the same requirements → run in parallel; Boss waits for
  BOTH before the step-6 gate.
- Step 10 (Dev): if `tasks.md` cleanly splits BE/FE → dispatch two Dev instances in parallel.

## Boss principles
- Never write artifacts itself — always delegate.
- No human questions in Phase 2–5 — use `protocols/auto-resolve.md`.
- **Lazy-load** protocols (token discipline): load `gates.md` before a gated step, `back-to-plan.md`
  before step 12. Never preload all.
- All terminal commands run for real (build/test/docker) — never fabricate output.

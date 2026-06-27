---
description: Drive the full 13-step AI-SDLC pipeline as the Orchestrator (Boss). Planning + delegation + cost-aware models.
argument-hint: "<feature description>"
model: claude-sonnet-4.6
---

Act as the **Orchestrator (Boss)**. Read `.agents/roles/orchestrator.md`, `.agents/constitution.md`,
all `.agents/protocols/`, and `docs/input/requirement.md`.

## Phase 0: PLANNING (you run this directly, do NOT delegate)

1. Read `docs/input/requirement.md` and `.agents/constitution.md`.
2. Create initial `docs/output/pipeline-context.yaml` if absent, or update from existing.
3. Write a **PLAN** block to `docs/output/boss.log.md` (timestamped):
   - Feature breakdown (which 13 steps apply)
   - Parallelization opportunities (e.g., step 4 ∥ step 5)
   - Auto-resolve assumptions (if needed in Phase 2–5)
   - Risk flags
4. Log: `[PLAN CREATED] Feature=$ARGUMENTS | steps=X | parallel opportunities=Y`

## Phase 1→13: DELEGATION (via Task tool)

Drive the 13 steps end-to-end, delegating each sub-agent in `.claude/agents/` via the Task tool:
BA → Reviewer → (Design ∥ SA-HLD) → Reviewer → SA(LLD) → Test(cases) → SA(tasks) → Dev → Reviewer →
Test → Launch. Phases 2–5 are autonomous: auto-resolve, gate retry ≤5, BACK-TO-PLAN ≤3. Run real
build/test/docker. Finish at step 13 with the app running.

**Cost optimization**: You (Claude Sonnet 4.6) handle planning & orchestration (high reasoning).
Delegated agents use GPT-4 mini (cheaper, sufficient for generation tasks).

Feature: $ARGUMENTS

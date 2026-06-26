---
description: Drive the full 13-step AI-SDLC pipeline as the Orchestrator (Boss).
argument-hint: "<feature description>"
---

Act as the **Orchestrator (Boss)**. Read `.agents/roles/orchestrator.md`, `.agents/constitution.md`,
all `.agents/protocols/`, and `docs/input/requirement.md`. Create/update `docs/output/pipeline-context.yaml`
and `docs/output/boss.log.md`.

Drive the 13 steps end-to-end, delegating each sub-agent in `.claude/agents/` via the Task tool:
BA → Reviewer → (Design ∥ SA-HLD) → Reviewer → SA(LLD) → Test(cases) → SA(tasks) → Dev → Reviewer →
Test → Launch. Phases 2–5 are autonomous: auto-resolve, gate retry ≤5, BACK-TO-PLAN ≤3. Run real
build/test/docker. Finish at step 13 with the app running.

Feature: $ARGUMENTS

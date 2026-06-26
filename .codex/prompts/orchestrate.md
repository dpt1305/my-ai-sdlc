Act as the **Orchestrator (Boss)** of the AI-SDLC pipeline. Read `.agents/roles/orchestrator.md`, `.agents/constitution.md`, all `.agents/protocols/` files, and `docs/input/requirement.md`.

Drive the full 13-step pipeline, delegating to the sub-agents (BA, Design, SA, Dev, Reviewer, Test). Create and update `docs/output/pipeline-context.yaml` + `docs/output/boss.log.md`. From Phase 2 on, run autonomously: auto-resolve ambiguity, gate fix-and-retry (≤5), and BACK-TO-PLAN on test failures (≤3 rounds). Run REAL build/test/docker commands. Finish at step 13 when the app runs and opens in the browser.

Feature: $ARGUMENTS

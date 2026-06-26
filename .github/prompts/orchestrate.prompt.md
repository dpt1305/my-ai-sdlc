---
mode: "orchestrator"
description: "Run the full 13-step AI-SDLC pipeline via the Orchestrator."
---

Use the Orchestrator workflow to run the end-to-end pipeline for the feature below.

Feature:
${input:feature:Describe the feature to implement}

Before execution, read and follow `AGENTS.md`, `.agents/roles/orchestrator.md`, `.agents/constitution.md`, and `.agents/protocols/*`.

Create/update:

- `docs/output/pipeline-context.yaml`
- `docs/output/boss.log.md`
- per-step reports under `docs/output/reports/`

Apply gate retries and BACK-TO-PLAN rules exactly as defined in protocols.

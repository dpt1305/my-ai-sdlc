# Protocol: STEP-RESULT + Pipeline Context — handoff contract

> Standardizes how sub-agents report back, and the shared state. Every handoff is a FILE.

## STEP-RESULT block (sub-agent → Boss)
Each sub-agent ENDS with this block (Boss parses it to update context + decide gates):

```
STEP-RESULT
step: 5
agent: sa
status: SUCCESS | FAILED
artifacts:
  - docs/3-architecture/system-diagram.md
  - docs/3-architecture/hld/MOD-AUTH.md
metrics: { modules: 3, apis: 12 }
verdict: APPROVED | CONDITIONS | REJECTED   # reviewer only
critical-issues:                            # if any
  - "HLD missing API contract for US-003"
report: docs/output/reports/05-sa-hld.md
```

## Pipeline Context (shared state)
File: `docs/output/pipeline-context.yaml` (template: `.agents/templates/pipeline-context.yaml`).
- **Created at step 0** with immutable fields: `feature-id`, `module-id`, `tech-stack`.
- **Updated after each step**: artifact paths + metrics parsed from STEP-RESULT.
- **Sub-agents READ it at startup** → know all upstream outputs without re-reading large sources.
  Boss never repeats information in prompts (token discipline).

## Rules
- Each artifact lives in one place; context stores **paths + metrics only**, never copied bodies.
- Recover after crash/tool switch: read `pipeline-context.yaml` + `boss.log.md` → know the step.

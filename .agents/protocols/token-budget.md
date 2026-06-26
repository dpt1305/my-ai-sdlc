# Protocol: Token Budget — be lean, stay effective

> Every agent minimizes token use WITHOUT losing correctness. Cheap context = more steps fit,
> faster runs, lower cost. Effectiveness is never traded for brevity on correctness-critical work.

## Rules (all agents)

1. **Read by reference, not by re-read.** Start from `pipeline-context.yaml` (paths + metrics).
   Open an upstream artifact only if the current step truly needs its body — never re-read large
   sources the context already summarizes.
2. **Lazy-load protocols.** Read a protocol file only when its step/gate applies
   (e.g. `gates.md` before a gate, `back-to-plan.md` before step 12). Never preload all.
3. **Emit, don't echo.** Write artifacts to disk; return a compact STEP-RESULT. Do NOT paste file
   bodies back into chat/context.
4. **Cite by ID.** Reference `US-/MOD-/FN-/TC-` IDs instead of restating requirements or code.
5. **Terse reports.** Reports are bullets/tables, no prose padding. State decisions + paths only.
6. **Scoped tools.** Read only the files a step needs; grep/glob to locate before opening.
7. **Fresh, small context per task.** One sub-agent per task with a minimal brief; don't carry
   prior-task chatter forward.

## Effectiveness guardrails (do NOT over-trim)

- Keep full acceptance criteria, API contracts, and failing-test details — these drive correctness.
- Auto-resolve decisions and gate verdicts are always logged in full (audit > brevity).
- When unsure whether detail is load-bearing, keep it and shorten prose elsewhere.

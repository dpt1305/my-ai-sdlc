# Protocol: Auto-Resolve — no human wait in Phase 2–5

> Goal: end-to-end autonomy. Ambiguity is resolved automatically, never pausing for a human
> (sole exception: Phase 1 — BA works with the human).

## When it applies
Any sub-agent (Phase 2–5) hits `[NEEDS CLARIFICATION]`, missing info, or multiple valid options.

## Procedure
1. **List** the viable options.
2. **Pick the optimal** by priority:
   `constitution.md` → `technical_architecture.md` → acceptance criteria → common convention.
3. **Log the decision** in the step report + `boss.log.md`:
   ```
   [AUTO-RESOLVE] step=7 question="session store?" decision="Redis (per tech-arch)" basis="technical_architecture.md §cache"
   ```
4. Continue — do not stop.

## Limits
- Auto-resolve must not violate `constitution.md` (e.g. no new libraries).
- A decision that conflicts with a principle → flag `[ISSUE]` in the report for the gate, rather
  than proceeding unilaterally.
- Phase 1 (BA): NO auto-resolve — BA asks the human up to 3 key questions to finalize requirements.

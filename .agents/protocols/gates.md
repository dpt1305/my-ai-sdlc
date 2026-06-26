# Protocol: Gates — automated quality control

> Gates are automatic checkpoints between steps. No manual human review in Phase 2–5.

## 1. Report Gate (EVERY step)
A step counts as done only when its report exists with all required sections in
`docs/output/reports/NN-<step>.md`. Missing → Boss asks the sub-agent to complete it; no advance.

## 1b. Human-Confirm Gate (after step 3 — MANDATORY)
The sole human go/no-go and the only allowed Boss pause. After the step-3 Review returns APPROVED:
1. Boss prints a compact requirement summary: scope, FR-/US- counts, P0 list, key clarifications.
2. Boss **stops and waits** for explicit human input:
   - `confirm` → proceed to step 4 (Phase 2 becomes fully autonomous).
   - `change: <note>` → loop back to BA (step 1/2) to revise the spec, then re-review.
3. Log: `[HUMAN-CONFIRM] decision=confirm|change note="..."`. Never skip or auto-pass this gate.

## 2. Review Gate (steps 3, 6, 11)
Reviewer returns `APPROVED` / `CONDITIONS` / `REJECTED`.
- `APPROVED` → advance.
- `CONDITIONS` → log conditions into context, advance, track downstream.
- `REJECTED` → **fix-and-retry loop**: the producing agent fixes per `critical-issues` → re-review.
  **Max 5 retries.** Still failing → `ESCALATED` (Partial Pass), log, continue.

## 3. Build Gate (step 10)
After Dev writes code, run real `npm install && npm run build`.
- Fail → Dev auto-fix → rebuild. **Max 5 retries.** Must pass before step 11.

## 4. Test Gate (step 12) — functional + security
Run real `npm test` (Vitest) + Playwright E2E for P0 flows + the **security suite** (`npm audit` +
security cases per `roles/test.md`).
- **PASS** (functional AND security) → step 13 (Launch).
- **FAIL** → trigger `protocols/back-to-plan.md` (return to step 7). Max 3 cycles, then `ESCALATED`
  → force step 13 with known defects documented. A **high/critical security** failure is a hard
  blocker: it cannot be ESCALATED past — keep cycling or stop and report.

## Gate logging
```
[GATE] step=6 type=review verdict=REJECTED retry=2/5 issues=[...]
```

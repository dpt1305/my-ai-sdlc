# Protocol: BACK-TO-PLAN — self-recovery on test failure

> Triggered when the **Test Gate (step 12) FAILs**. A redesign-level fix loop, not just a code patch.

## Recovery loop
From step 12 FAIL, Boss returns and re-runs the chain:

```
12 FAIL → 7 (re-LLD) → 8 (re-test-cases) → 9 (re-tasks)
        → 10 (re-implement + build) → 11 (re-review code) → 12 (re-test)
```

- On each re-plan, Boss passes **failure context** (which tests failed, expected vs actual) to SA/Dev.
- **Max 3 full cycles.** Still failing → `ESCALATED` → force step 13 with known defects, documented
  in `tests/report/` and `boss.log.md`.

## Why return to step 7 (LLD), not just step 10 (code)
Test failures usually stem from detail design (LLD) or missing test cases, not only code. Returning
to step 7 fixes the root: LLD → test cases → tasks → code → review → test.

## Logging
```
[BACK-TO-PLAN] cycle=1/3 trigger="TC-012 fail: lock after 5 wrong attempts not enforced" target=step7
```

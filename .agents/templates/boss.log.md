# Boss Log — orchestration journal (timestamp every decision)

> Orchestrator appends only. Used for audit + crash recovery.

```
[2026-06-26 14:00:00] [PROCESSING] step=0 detect mode=CREATE feature=001-login
[2026-06-26 14:00:05] [COMPLETE]   step=1 agent=ba artifacts=docs/1-requirements/PRD.md
[2026-06-26 14:02:00] [COMPLETE]   step=2 agent=ba stories=8 p0=3
[2026-06-26 14:03:00] [GATE]       step=3 type=review verdict=APPROVED
[2026-06-26 14:05:00] [AUTO-RESOLVE] step=7 q="session store?" decision="Redis" basis="tech-arch §cache"
[2026-06-26 14:20:00] [GATE]       step=12 type=test result=FAIL failing=TC-012
[2026-06-26 14:20:01] [BACK-TO-PLAN] cycle=1/3 target=step7
...
[2026-06-26 14:45:00] [END] status=complete url=http://localhost:5173
```

Labels: `[PROCESSING] [COMPLETE] [ISSUE] [AUTO-RESOLVE] [GATE] [BACK-TO-PLAN] [END]`.

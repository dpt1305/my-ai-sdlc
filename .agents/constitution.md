# Constitution — immutable pipeline law

> Supreme rules. Every agent (including the Orchestrator) obeys unconditionally.
> Reusing this kit on a new project: **keep the 5 principles**, rewrite only *Product Scope*.

## 5 non-negotiable principles

1. **Requirement-First** — Spec is written BEFORE code; code conforms to spec, never the reverse.
   Every artifact traces back to a `FR-`/`US-`. Requirement quality is enforced via SpecKit
   (`.agents/frameworks/speckit.md`).
2. **Traceability** — Every decision, assumption, and retry is logged (timestamped) in `boss.log.md`;
   every artifact path is recorded in `pipeline-context.yaml`. Audit-ready.
3. **TDD & Security** — Test cases (functional + security) come before/with code. "Done" needs real
   test evidence (never fabricated). Security is a release blocker, not an afterthought.
4. **Increments** — Small feature/module slices, each behind a gate. No big-bang.
5. **Simplicity** — No library/framework outside `technical_architecture.md`. Simplest solution that
   meets the requirement.
6. **File Isolation** — Each feature gets its own `pipeline-context.yaml`, `boss.log.md`, and state files.
   **NEVER edit `.agents/templates/*` directly.** COPY templates to `docs/output/`, then customize the copies.
   See `CONVENTIONS.md` for rules.

## Automation level (KEY)

Human touchpoints are **exactly two**, both in Phase 1:
- **Authoring** — the human writes `docs/input/requirement.md`; BA expands it (steps 1–2).
- **Human-Confirm gate (MANDATORY)** — after the Reviewer approves requirements (step 3), the
  Orchestrator **PAUSES** and waits for explicit human confirmation before step 4. This is the single
  go/no-go and the only place Boss is allowed to pause.

**Phase 2 onward (after confirmation): FULLY AUTONOMOUS.** Boss drives; sub-agents run; ambiguity →
**auto-resolve**; gate failure → **fix & retry**; test failure → **BACK-TO-PLAN**. No further human wait.

## Security baseline (all code paths)

Map to OWASP Top 10. Enforce: authn/authz & access control (no IDOR), input validation (SQLi/XSS),
secrets/sensitive-data protection, dependency vulnerability checks (`npm audit`), security headers/HTTPS.
The Test agent owns the security suite (`.agents/roles/test.md`); the Reviewer checks it at the code gate.

## Token discipline

All agents follow `.agents/protocols/token-budget.md`: read by reference, lazy-load protocols, emit
artifacts (don't echo), cite by ID. Lean context, never at the cost of correctness.

## Product Scope Constraints  *(rewrite per project)*

- Domain: `[short description]`
- Out of scope: `[list]`
- Tech constraints: per `docs/input/technical_architecture.md`

## Default tech stack (sync with technical_architecture.md)

- FE: React + TypeScript (Vite) · BE: Node.js + TypeScript
- Test: Vitest (unit/integration) + Playwright (E2E) · Diagrams: Mermaid

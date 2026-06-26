# Framework: SpecKit (SDD) — raise requirement quality

> GitHub Spec-Driven Development (`github/spec-kit`) is the framework that hardens Phase 1. A complete,
> AI-parseable **spec is the single source of truth**; everything downstream traces back to it.

## Why (the quality lever)
Risk concentrates at the input. A vague requirement ships the wrong product fast. SpecKit removes
ambiguity *before* design/code by forcing a structured spec + an explicit clarify pass.

## 3 principles
1. **Spec first, code last** — code conforms to spec, never the reverse.
2. **Living spec** — the spec IS the pipeline input, not a side document; every artifact links to a `US-`.
3. **AI-executable** — spec is structured so agents parse, validate, and act on it.

## Mapping to this pipeline (Phase 1)
| SpecKit command | Our step | Output |
|-----------------|----------|--------|
| `speckit.constitution` | `.agents/constitution.md` | governance + principles (already ours) |
| `speckit.specify` | Step 1 (BA) | `docs/1-requirements/spec.md` + `PRD.md` |
| `speckit.clarify` | Step 2 (BA) | resolve `[NEEDS CLARIFICATION]` → `user-stories.md` |
| `speckit.plan` / `speckit.tasks` *(optional)* | Steps 5/9 (SA) | HLD + `tasks.md` |

## Spec contract (`docs/1-requirements/spec.md`)
The authoritative artifact. Must contain: scope (in/out), functional requirements as
`FR-XXX SHALL …` statements, non-functional (perf, **security**, a11y), user stories with
Given/When/Then acceptance criteria, and an explicit `Clarifications` log (question → decision).
No `[NEEDS CLARIFICATION]` may remain when the spec leaves Phase 1.

## Rule
Reviewer (step 3) and the Human-Confirm gate validate **against `spec.md`**. Downstream agents treat
`spec.md` as truth; if reality conflicts, fix the spec first. Token note: cite `FR-/US-` IDs, never restate.

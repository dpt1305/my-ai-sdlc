# Technical Architecture — [Project name]

> Filled by a human (or SA). Must MATCH `.agents/constitution.md` and copilot-instructions.
> The pipeline MUST NOT use libraries outside the list here (Constitution §5 Simplicity).

## Tech stack
| Layer | Choice |
|-------|--------|
| Frontend | React + TypeScript (Vite) |
| Backend | Node.js + TypeScript |
| Database | [e.g. MySQL / PostgreSQL] |
| Auth | [e.g. JWT] |
| Test | Vitest + Playwright |
| Packaging | Docker Compose |

## Module structure
[Outline of modules: MOD-AUTH, MOD-USER, ...]

## API design principles
[REST/JSON, versioning, error format, ...]

## Testing strategy
[Unit/integration with Vitest, E2E with Playwright for P0 flows.]

## Allowed libraries (allowlist)
- [list — the pipeline may not add anything outside this list]

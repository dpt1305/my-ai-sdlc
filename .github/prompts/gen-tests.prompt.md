---
mode: 'test'
description: 'Generate tests covering the acceptance criteria of a user story.'
---

Read the acceptance criteria of **${input:story:US ID, e.g. US-001}** in
`docs/1-requirements/user-stories.md` and the related code in `src/`. Write tests (Vitest
and/or Playwright) fully covering the happy path + edge cases, and write them to `tests/`. Run the
tests, and update `tests/traceability.md` with the actual results (PASS/FAIL).

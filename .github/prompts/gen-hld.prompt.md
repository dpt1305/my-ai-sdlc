---
mode: 'sa'
description: 'Generate a High Level Design for a module from user stories.'
---

Read `docs/1-requirements/user-stories.md`. For module **${input:module:Module name, e.g. MOD-AUTH}**,
create an HLD document following the structure in the SA chat mode and write it to
`docs/3-architecture/hld/${input:module}.md`: responsibilities, US served, API contract,
dependencies, and 1–2 short ADRs. Include a Mermaid diagram if relevant.

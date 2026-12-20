# Agent instructions

Read `CLAUDE.md` before doing anything. It is the project brief for every coding agent, Codex included: how work is done, the architecture, the gotchas and the conventions.

This file exists because Codex loads `AGENTS.md` and not `CLAUDE.md`. Keep the rules in `CLAUDE.md`; don't copy them here.

<!-- ai-engineering-system:standalone:start -->
## Shared engineering practices

Use the pinned library in .ai/project.yml and the settings in .ai/engineering.json.
For issue-scoped code, skills or docs work, invoke engineering-work before implementation.
Use assess-project, adopt-standard, verify-change or evaluate-workflow when applicable.
Existing project instructions remain applicable; stop on a material conflict.
Create/reuse a GitHub issue before implementation and record skill/evidence and ADR disposition.
Native entries share an ignored immutable cache; do not edit generated pointers or cached procedures.
<!-- ai-engineering-system:standalone:end -->

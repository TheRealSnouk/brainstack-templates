# Decisions — brainstack-templates

Append-only, newest at the bottom. Never edit an old entry; supersede it.
User-facing release notes belong in `CHANGELOG.md`, not here.

## Before 2026-12-20 (seeded from AGENTS.md + README)
- Every stack ships in all five formats (Claude, AGENTS, Gemini, Cursor,
  Copilot) with the same rules: users pick their tool, not a rule subset.
- Free templates (MIT) alongside the paid `brainstack` CLI: templates are
  the top of funnel and the goodwill; the CLI sells automation.
- Copy-paste over installers: zero dependencies, works in any repo today.
- Root `AGENTS.md` is this repo's live agent file and must never be
  replaced by a template from `templates/`.

## 2026-12-20
- Own brain added (`docs/brain/` + append-only pointer in root
  `AGENTS.md`), preserve-first, in the rollout across all of owner's
  non-fork repos. Templates, memory, extras, and docs untouched.

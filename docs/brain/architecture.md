# Architecture — brainstack-templates

Seeded 2026-12-20 from README.md, AGENTS.md, and the repo layout.

## What this is
Free, copy-paste "brain files" for AI coding tools (CLAUDE.md, AGENTS.md,
GEMINI.md, Cursor `.mdc`, Copilot instructions) across project types
(web apps, Godot/Unity games, Discord bots, Python, and more), plus a
memory system users copy into their own repos. MIT licensed.

## Layout (public repo, default branch `main`)
- `templates/` — per-project-type brain files, one folder per stack, each
  in all five tool formats (per AGENTS.md: keep the five in sync).
- `memory/` — copy-in memory system, incl. template `memory/docs/brain/`
  files for users. Template content, not this repo's memory.
- `extras/` — optional add-ons (e.g. one-source pointer-file setup).
- Root docs: `README.md` (front door), `FAQ.md`, `CONTRIBUTING.md`,
  `CHANGELOG.md`, `LICENSE`, and the live root `AGENTS.md` for this repo.
- `docs/brain/` — this repo's own brain (added 2026-12-20).

## How it ships
No build, no runtime: users copy files. Quality = correctness of the
markdown, working relative links, and the five formats staying in sync.
Companion product repo: `brainstack` (the paid CLI); keep cross-references
accurate when either side changes.

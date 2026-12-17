# Changelog

All notable changes to `brainstack-templates` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), dated by git commit history (`YYYY-MM-DD`).

## [Unreleased]

## [2026-12-17]

### Added
- `templates/api-backend/` (Node / Postgres API backend) across all five tool formats (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursor/rules/project.mdc`, `.github/copilot-instructions.md`) and `templates/api-backend/README.md`, covering auth, validation, consistent error envelopes, rate limiting, forward-only migrations, env/secrets rules, integration tests, deployment, and `docs/brain/` handoff rules.
- `templates/claude-code-skill/` with an installable Claude Code Agent Skill (`.claude/skills/brain-folder/SKILL.md`), its starter brain files (`.claude/skills/brain-folder/templates/`: `NOW.md`, `decisions.md`, `gotchas.md`, `architecture.md`, `glossary.md`), and installation `README.md` automating the `docs/brain/` session-start, decision/gotcha logging, and `NOW.md` handoff workflow.

### Changed
- Added the `api-backend` template set to the root `README.md` templates table and linked `templates/claude-code-skill/` from the `Extras` table.

## [2026-12-15]

### Added
- `CHANGELOG.md` tracking repository history back to the initial release.
- `FAQ.md` answering common questions on brain files, tool selection, one-source-of-truth setups (including Windows symlink caveats), template placement, privacy, and generator exports.

### Changed
- Linked `FAQ.md` and `CHANGELOG.md` from `README.md`.
- Documented the web generator's **Load example** preview and **Download all 5 (.zip)** bundle in `README.md`, and added the **Brain folder handoff loop** section (`293abd5`).

## [2026-12-14]

### Changed
- Polished root `README.md` with quickstart, template table, handoff example, and badges (`830a106`).

## [2026-12-13]

### Added
- `templates/mobile-app/` (Expo / React Native) across all five tool formats (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursor/rules/project.mdc`, `.github/copilot-instructions.md`) and `templates/mobile-app/README.md` (`2cc9b51`).

### Changed
- Added the `mobile-app` template set to the root `README.md` template list.

## [2026-10-20]

### Added
- Initial release (`01b66f7`) with six starter template sets in `templates/`: `web-app`, `python-data`, `godot-game`, `unity-game`, `discord-bot`, and `general` (five formats each plus per-template `README.md`).
- Long-term memory starter files in `memory/docs/brain/`: `NOW.md`, `architecture.md`, `decisions.md`, `glossary.md`, and `gotchas.md`.
- Multi-tool and scoped rule examples in `extras/`: `global/`, `one-source-of-truth/`, and `scoped-rules/`.
- Repository docs and governance files: `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, and MIT `LICENSE`.

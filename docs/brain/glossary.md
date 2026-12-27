# Glossary — brainstack-templates

- **Brain file** — an instruction/memory file an AI coding tool reads at
  session start (CLAUDE.md, AGENTS.md, GEMINI.md, Cursor rules, Copilot
  instructions). The product of this repo.
- **The five formats** — Claude, AGENTS (Codex et al.), Gemini, Cursor
  `.mdc`, Copilot. Same rules, tool-specific filenames/frontmatter.
- **Stack template** — one folder under `templates/` per project type.
- **Memory system** — `memory/`: copy-in `docs/brain/`-style files so a
  user's repo accumulates decisions/gotchas across sessions.
- **One-source / pointer files** — `extras/` pattern: full rules in one
  file, the other four formats as thin pointers to it.
- **Own brain vs template brain** — `docs/brain/` is this repo's memory;
  `memory/docs/brain/` is template content for users. Never confuse them.
- **Preserve-first** — additions/appends only; never delete or overwrite
  owner's existing data without explicit say-so.

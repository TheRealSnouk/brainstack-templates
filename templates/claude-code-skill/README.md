# Brain Folder Skill for Claude Code

An installable [Claude Code skill](https://code.claude.com/docs/en/skills) (`.claude/skills/brain-folder/SKILL.md`) that runs the BrainStack `docs/brain/` session-memory and handoff loop automatically at session start, during technical decisions or debugging, and at session wrap-up.

Unlike the project rule templates in [`../`](../), this is a reusable Claude Code `SKILL.md` package triggered automatically from its YAML `description` (or manually via `/brain-folder`).

## What's included

- [`.claude/skills/brain-folder/SKILL.md`](.claude/skills/brain-folder/SKILL.md) — `brain-folder` skill defining the `NOW.md` + `git status` + `decisions.md` + `gotchas.md` handoff workflow and zero-secrets guardrail.
- [`templates/`](.claude/skills/brain-folder/templates/) — starter `NOW.md`, `decisions.md`, `gotchas.md`, `architecture.md`, and `glossary.md` the skill copies into a project that has no `docs/brain/` yet.

Invoke it as `/brain-folder` (the skill folder name is the command). Claude Code merged custom commands into skills, so no separate `.claude/commands/` file is needed; older command files still load if your project already has one.

## Install

### Option A: Per-project (recommended)

Copy `.claude/skills/brain-folder/` into your project root so everyone on the repo gets the skill cleanly:

```bash
mkdir -p .claude/skills/brain-folder
curl -fsSL -o .claude/skills/brain-folder/SKILL.md \
  https://raw.githubusercontent.com/TheRealSnouk/brainstack-templates/main/templates/claude-code-skill/.claude/skills/brain-folder/SKILL.md
```

If your project does not have a `docs/brain/` yet, copy the starter files that ship inside the skill folder:

```bash
mkdir -p docs/brain
for f in NOW decisions gotchas architecture glossary; do
  curl -fsSL -o "docs/brain/$f.md" \
    "https://raw.githubusercontent.com/TheRealSnouk/brainstack-templates/main/templates/claude-code-skill/.claude/skills/brain-folder/templates/$f.md"
done
```

Then commit `.claude/skills/` and `docs/brain/` with your code. The same starter set also lives in this repo at [`memory/docs/brain/`](../../memory/docs/brain/) if you prefer copying from a checkout.

### Option B: Global (all your projects)

Copy the `brain-folder/` directory into your personal Claude Code skills folder:

- **macOS / Linux:** `~/.claude/skills/brain-folder/SKILL.md`
- **Windows:** `%USERPROFILE%\.claude\skills\brain-folder\SKILL.md`

```bash
mkdir -p ~/.claude/skills/brain-folder
curl -fsSL -o ~/.claude/skills/brain-folder/SKILL.md \
  https://raw.githubusercontent.com/TheRealSnouk/brainstack-templates/main/templates/claude-code-skill/.claude/skills/brain-folder/SKILL.md
```

Start a fresh Claude Code session and test with `/brain-folder` or ask: *"Start by checking docs/brain/NOW.md and git status."* Global skills have no project `docs/brain/`, so keep the starter files in each project instead (Option A).

## How it pairs with `CLAUDE.md` and `memory/docs/`

| Layer | File | Role |
|---|---|---|
| **Project rules** | `CLAUDE.md` (from any starter in [`../../README.md#templates`](../../README.md#templates)) | Always-on stack versions, build/test commands, security boundaries |
| **Skill SOP** | `.claude/skills/brain-folder/SKILL.md` | Loaded on demand for session start/end, logging decisions/gotchas, and handoffs |
| **Living memory** | [`docs/brain/`](../../memory/docs/brain/) (`NOW.md`, `decisions.md`, `gotchas.md`, `architecture.md`, `glossary.md`) | Versioned state updated across sessions |

Official docs: [Claude Code skills](https://code.claude.com/docs/en/skills) · [Claude Code memory](https://code.claude.com/docs/en/memory) · [AI long-term memory guide](https://brainstack.pages.dev/guides/ai-long-term-memory-backup/)

<p align="center">
  <a href="https://brainstack.pages.dev"><img src="https://brainstack.pages.dev/logo.svg" width="72" height="72" alt="BrainStack logo"></a>
</p>

<h1 align="center">BrainStack Templates</h1>

<p align="center"><b>Give your AI a brain — templates so Claude Code, Cursor, Copilot, Gemini CLI and Antigravity stop forgetting your project</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <a href="#templates"><img src="https://img.shields.io/badge/templates-35_(7_types_%C3%97_5_formats)-0f766e.svg" alt="Templates: 35 (7 types x 5 formats)"></a>
  <a href="https://brainstack.pages.dev/generator/"><img src="https://img.shields.io/badge/generator-live_in_browser-4f46e5.svg" alt="Brain File Generator"></a>
</p>

<p align="center">
  <a href="https://brainstack.pages.dev/generator/"><strong>Brain File Generator</strong></a> ·
  <a href="https://brainstack.pages.dev/guides/">Guides</a> ·
  <a href="https://brainstack.pages.dev/#newsletter">Newsletter</a> ·
  <a href="https://x.com/BrainStacksAI">@BrainStacksAI</a>
</p>

---

Every new AI chat starts cold. A **brain file** is a concise Markdown file in your repository that your coding tool loads automatically—pinning your stack, commands, rules, and memory layout so you stop repeating yourself.

Copy a template below, or pre-fill one in your browser with the free [BrainStack Brain File Generator](https://brainstack.pages.dev/generator/) (nothing is uploaded; downloads all 5 formats plus `docs/brain/` starter files in one zip).

## 30-second quickstart

1. **Pick a template folder** from the [Templates](#templates) table below.
2. **Copy the file(s) to the exact path in your project root:**
   - Claude Code → `CLAUDE.md`
   - AGENTS.md agents → `AGENTS.md`
   - Gemini CLI / Antigravity → `GEMINI.md`
   - Cursor → `.cursor/rules/project.mdc`
   - GitHub Copilot → `.github/copilot-instructions.md`
3. **Fill every `TODO`** with your real versions, commands, and constraints. Delete lines that do not apply (aim for under ~150 lines).
4. **Commit it to git** (and optionally copy [`memory/docs/`](memory/docs/) into your project root for persistent session handoffs).

Verify it loaded in a fresh session: ask *"What are the rules for this project, and what command runs the tests?"*

```bash
curl -fsSL -o AGENTS.md https://raw.githubusercontent.com/TheRealSnouk/brainstack-templates/main/templates/web-app/AGENTS.md
```

## Templates

Every project type ships in all 5 formats with identical rules formatted for each tool.

| Project type | Who it's for | Formats |
|---|---|---|
| [`web-app`](templates/web-app/) | Builders shipping Vite, vanilla JS, or React sites and static web apps | [CLAUDE.md](templates/web-app/CLAUDE.md) · [AGENTS.md](templates/web-app/AGENTS.md) · [GEMINI.md](templates/web-app/GEMINI.md) · [project.mdc](templates/web-app/.cursor/rules/project.mdc) · [copilot-instructions.md](templates/web-app/.github/copilot-instructions.md) |
| [`mobile-app`](templates/mobile-app/) | Cross-platform iOS/Android devs (Expo / React Native or Flutter) protecting permissions & signing keys | [CLAUDE.md](templates/mobile-app/CLAUDE.md) · [AGENTS.md](templates/mobile-app/AGENTS.md) · [GEMINI.md](templates/mobile-app/GEMINI.md) · [project.mdc](templates/mobile-app/.cursor/rules/project.mdc) · [copilot-instructions.md](templates/mobile-app/.github/copilot-instructions.md) |
| [`discord-bot`](templates/discord-bot/) | Bot makers on Node.js + discord.js v14 keeping tokens out of code and intents minimal | [CLAUDE.md](templates/discord-bot/CLAUDE.md) · [AGENTS.md](templates/discord-bot/AGENTS.md) · [GEMINI.md](templates/discord-bot/GEMINI.md) · [project.mdc](templates/discord-bot/.cursor/rules/project.mdc) · [copilot-instructions.md](templates/discord-bot/.github/copilot-instructions.md) |
| [`godot-game`](templates/godot-game/) | Indie devs on Godot 4 + GDScript pinning engine versions so AI avoids Godot 3 syntax | [CLAUDE.md](templates/godot-game/CLAUDE.md) · [AGENTS.md](templates/godot-game/AGENTS.md) · [GEMINI.md](templates/godot-game/GEMINI.md) · [project.mdc](templates/godot-game/.cursor/rules/project.mdc) · [copilot-instructions.md](templates/godot-game/.github/copilot-instructions.md) |
| [`unity-game`](templates/unity-game/) | Unity C# devs protecting `.unity` scenes, prefabs, and `.meta` files from raw edits | [CLAUDE.md](templates/unity-game/CLAUDE.md) · [AGENTS.md](templates/unity-game/AGENTS.md) · [GEMINI.md](templates/unity-game/GEMINI.md) · [project.mdc](templates/unity-game/.cursor/rules/project.mdc) · [copilot-instructions.md](templates/unity-game/.github/copilot-instructions.md) |
| [`python-data`](templates/python-data/) | Data/automation builders keeping raw datasets read-only and transformations reproducible | [CLAUDE.md](templates/python-data/CLAUDE.md) · [AGENTS.md](templates/python-data/AGENTS.md) · [GEMINI.md](templates/python-data/GEMINI.md) · [project.mdc](templates/python-data/.cursor/rules/project.mdc) · [copilot-instructions.md](templates/python-data/.github/copilot-instructions.md) |
| [`general`](templates/general/) | Anyone starting a custom stack who wants a clean, neutral rule skeleton | [CLAUDE.md](templates/general/CLAUDE.md) · [AGENTS.md](templates/general/AGENTS.md) · [GEMINI.md](templates/general/GEMINI.md) · [project.mdc](templates/general/.cursor/rules/project.mdc) · [copilot-instructions.md](templates/general/.github/copilot-instructions.md) |

### Extras

| Folder | What's inside |
|---|---|
| [`memory/`](memory/) | Starter `docs/brain/` folder with session handoff, decision log, architecture, gotchas, and glossary templates |
| [`extras/one-source-of-truth/`](extras/one-source-of-truth/) | Single `AGENTS.md` plus thin pointer files (`CLAUDE.md` with `@AGENTS.md`, Gemini CLI `settings.json`, Copilot pointer) |
| [`extras/scoped-rules/`](extras/scoped-rules/) | Path/glob-scoped rule examples (Cursor `globs`, Claude `.claude/rules`, Copilot `applyTo`, Antigravity `.agents/rules`) |
| [`extras/global/`](extras/global/) | Personal `about-me.md` rules for `~/.claude/CLAUDE.md` or `~/.gemini/GEMINI.md` |

## Project memory folder (`docs/brain/`)

Your brain file holds **rules**; `docs/brain/` holds **what agents learn** across sessions. Copy [`memory/docs/`](memory/docs/) into your repo root:

| File | Purpose |
|---|---|
| [`docs/brain/NOW.md`](memory/docs/brain/NOW.md) | Live session handoff contract (`Done`, `Next`, `Open questions`) |
| [`docs/brain/decisions.md`](memory/docs/brain/decisions.md) | Append-only decision log (`Date`, `Decision`, `Why`, `Alternatives considered`) |
| [`docs/brain/gotchas.md`](memory/docs/brain/gotchas.md) | Cost-time-once pitfalls so later sessions do not repeat them |
| [`docs/brain/architecture.md`](memory/docs/brain/architecture.md) | Short system overview, code map, and data flow |
| [`docs/brain/glossary.md`](memory/docs/brain/glossary.md) | Project-specific terms that tools should use consistently |

### Read-first / update-last loop

1. **Session start (read first):** Open `docs/brain/NOW.md` and run `git status` before editing. Trust on-disk state and `NOW.md` over stale chat history.
2. **During work:** Append non-obvious choices to `decisions.md` (never rewrite prior entries) and one-line traps to `gotchas.md`.
3. **Session end (update last):** Refresh `NOW.md` with **Done**, **Next**, and **Open questions** before handing off.

### Multi-agent handoff example: Antigravity → Hermes

**Antigravity ends its session** by updating `docs/brain/NOW.md`:

```markdown
## Last session (2026-12-14)
- Done: Added Stripe Checkout endpoint (`functions/api/checkout.js`) and unit test
- Not finished: Webhook handler not wired yet

## Next up
1. Implement `functions/api/stripe-webhook.js` verifying `Stripe-Signature`
2. Add mocked webhook test in `tests/checkout.test.mjs`

## Open questions
- Should completed sponsors land on `/sponsor/?paid=<plan>` or a dedicated `/sponsor/thanks/` page?
```

**Hermes starts the next session** by reading `docs/brain/NOW.md`, checking `git status` (never overwriting uncommitted edits), scanning `gotchas.md`, and picking up directly at item #1—leaving the open question flagged instead of guessing.

## Which file does my tool read?

| Tool | Filename | Location |
|---|---|---|
| **Claude Code** | `CLAUDE.md` | Project root (or `.claude/CLAUDE.md`); global `~/.claude/CLAUDE.md` (also reads `AGENTS.md` when no `CLAUDE.md` exists; supports `@path` imports) |
| **AGENTS.md agents** (Codex, Cursor, Copilot cloud agent, Antigravity, others) | `AGENTS.md` | Project root; nested `AGENTS.md` files add folder-scoped rules |
| **Gemini CLI & Google Antigravity** | `GEMINI.md` | Project root and subfolders; global `~/.gemini/GEMINI.md` (plain Markdown, no frontmatter) |
| **Cursor** | `.cursor/rules/project.mdc` | `.cursor/rules/*.mdc` with YAML frontmatter (`description`, `globs`, `alwaysApply`); also reads `AGENTS.md` |
| **GitHub Copilot** | `.github/copilot-instructions.md` | `.github/` directory; path-specific rules go in `.github/instructions/*.instructions.md` with `applyTo` |

Not sure where to start? Use **`AGENTS.md`** — the widest set of tools reads it. Full comparison: [GEMINI.md vs CLAUDE.md vs AGENTS.md vs Cursor rules vs Copilot](https://brainstack.pages.dev/guides/ai-rules-file-formats/).

## Guides & official docs

- Guides: [What a brain file is](https://brainstack.pages.dev/guides/what-is-a-brain-file/) · [Rules file formats](https://brainstack.pages.dev/guides/ai-rules-file-formats/) · [GEMINI.md for Gemini CLI & Antigravity](https://brainstack.pages.dev/guides/gemini-md-gemini-cli-antigravity/) · [Vibe-coded web app setup](https://brainstack.pages.dev/guides/vibe-coded-web-app-setup/) · [Godot & Unity setup](https://brainstack.pages.dev/guides/game-dev-ai-setup-godot-unity/) · [Discord bot setup](https://brainstack.pages.dev/guides/discord-bot-ai-setup/) · [Long-term memory & backups](https://brainstack.pages.dev/guides/ai-long-term-memory-backup/)
- Official docs: [Claude Code memory](https://code.claude.com/docs/en/memory) · [AGENTS.md](https://agents.md) · [Gemini CLI GEMINI.md](https://geminicli.com/docs/cli/gemini-md/) · [Antigravity rules](https://antigravity.google/docs/rules/) · [Cursor rules](https://cursor.com/docs/context/rules) · [Copilot custom instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)

Updates & starter pack zip: [BrainStack newsletter](https://brainstack.pages.dev/#newsletter) · Found a doc change? [Open an issue](https://github.com/TheRealSnouk/brainstack-templates/issues).

## Contributing & License

- **Contributing:** See [CONTRIBUTING.md](CONTRIBUTING.md). Fixes, updated tool docs, and new project types are welcome.
- **License:** [MIT](LICENSE) — free to use in personal or commercial projects.

<sub>BrainStack is independent and not affiliated with Anthropic, Google, OpenAI, Cursor (Anysphere), or GitHub. Product names are trademarks of their owners.</sub>

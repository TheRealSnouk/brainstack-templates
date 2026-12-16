# Frequently Asked Questions

Answers for setting up, customizing, and maintaining BrainStack brain files in your repository.

---

## 1. What is a brain file, and why does my AI keep forgetting my project?

Every new chat or agent session starts with an empty memory of your codebase. Without persistent instructions, the assistant repeatedly forgets your tech stack, test commands, folder layout, coding rules, and past mistakes.

A **brain file** is a plain-text Markdown (or `.mdc`) instructions file placed in your repository that AI coding tools read automatically at the start of a session. Instead of re-explaining your project in every prompt, you keep your commands, architecture, boundaries, and gotchas in version control right alongside your code.

Read the full walkthrough: [What is a Brain File?](https://brainstack.pages.dev/guides/what-is-a-brain-file/)

---

## 2. Which file should I use?

Use the format your AI coding tool reads automatically:

| File | Tools that read it |
| --- | --- |
| `AGENTS.md` | OpenAI Codex, Cursor (native support), and other tools using the `AGENTS.md` standard |
| `CLAUDE.md` | Claude Code |
| `GEMINI.md` | Gemini CLI and Google Antigravity |
| `.cursor/rules/*.mdc` | Cursor (e.g., `.cursor/rules/project.mdc` or scoped rules) |
| `.github/copilot-instructions.md` | GitHub Copilot |

Each template set in [`templates/`](templates/) includes all five formats with matching guidance so you can pick the exact file(s) your workflow uses.

Read the comparison guide: [AI Rules File Formats](https://brainstack.pages.dev/guides/ai-rules-file-formats/) · [`GEMINI.md` for Gemini CLI & Antigravity](https://brainstack.pages.dev/guides/gemini-md-gemini-cli-antigravity/)

---

## 3. How do I use multiple AI tools on one repo without maintaining five copies?

Keep one canonical instructions file in `AGENTS.md` at the repository root and point the other tools to it with thin wrapper files. See [`extras/one-source-of-truth/README.md`](extras/one-source-of-truth/README.md) for drop-in examples:

- `AGENTS.md` — holds your full project instructions (Cursor reads this natively).
- `CLAUDE.md` — single line `@AGENTS.md`.
- `.gemini/settings.json` — configures `context.fileName` to include `AGENTS.md` (with `GEMINI.md` included alongside).
- `.github/copilot-instructions.md` — short pointer instructing GitHub Copilot to read `AGENTS.md`.

**Windows symlink note:** Linking `CLAUDE.md` to `AGENTS.md` with a filesystem symlink works on macOS and Linux, but git symlinks can misbehave on Windows unless symlink support is explicitly enabled. Thin pointer files are the safer cross-platform choice.

For path-specific or user-wide preferences alongside your main file, see [`extras/scoped-rules/README.md`](extras/scoped-rules/README.md) and [`extras/global/README.md`](extras/global/README.md).

---

## 4. Where do the templates go in my project, and what should I edit first?

1. Pick a starter from [`templates/`](templates/) — [`web-app`](templates/web-app/), [`mobile-app`](templates/mobile-app/), [`python-data`](templates/python-data/), [`godot-game`](templates/godot-game/), [`unity-game`](templates/unity-game/), [`discord-bot`](templates/discord-bot/), or [`general`](templates/general/) — or generate tailored files with the [Brain File Generator](https://brainstack.pages.dev/generator/).
2. Copy the file for your tool into your project's root directory (keep `.cursor/rules/project.mdc` under `.cursor/rules/` and `.github/copilot-instructions.md` under `.github/`).
3. **Edit `TODO` placeholders first:** fill in your exact install, build, lint, and test commands, core directories, and non-negotiable rules.
4. **Delete what doesn't apply:** strip placeholder comments or irrelevant sections so the file stays focused and scannable.
5. **Add long-term memory (optional):** copy [`memory/docs/brain/`](memory/docs/brain/) (`NOW.md`, `architecture.md`, `decisions.md`, `glossary.md`, `gotchas.md`) into `docs/brain/` inside your repo so active session handoffs (`NOW.md` and `gotchas.md`) stay out of your root brain file.

Stack & memory guides:
- [AI Long-Term Memory Backup](https://brainstack.pages.dev/guides/ai-long-term-memory-backup/)
- [Vibe-Coded Web App Setup](https://brainstack.pages.dev/guides/vibe-coded-web-app-setup/)
- [Game Dev AI Setup (Godot & Unity)](https://brainstack.pages.dev/guides/game-dev-ai-setup-godot-unity/)
- [Discord Bot AI Setup](https://brainstack.pages.dev/guides/discord-bot-ai-setup/)

---

## 5. Is BrainStack free, and does the web generator upload my code or data?

- **Free & open source:** `brainstack-templates` is released under the [MIT License](LICENSE). You can use, modify, and ship these templates in personal or commercial repositories with no attribution required. The guides and web generator on [brainstack.pages.dev](https://brainstack.pages.dev/) are free to use.
- **No uploads in the generator:** The [Brain File Generator](https://brainstack.pages.dev/generator/) runs in your browser and does not upload your project details or generated files to a server. You can click **Load example** to preview a pre-filled setup, customize it, and export every tool format together via **Download all 5 (.zip)**.
- **See also:** [Privacy Policy](https://brainstack.pages.dev/privacy/) · [All Guides](https://brainstack.pages.dev/guides/) · [CHANGELOG](CHANGELOG.md)

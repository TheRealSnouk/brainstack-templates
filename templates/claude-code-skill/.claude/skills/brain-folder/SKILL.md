---
name: brain-folder
description: Maintain durable project memory and session handoffs in docs/brain/. Use at session start to load NOW.md and check git status, during work to log architectural decisions and costly bugs in decisions.md and gotchas.md, and at session end or handoff to update NOW.md before committing.
---

# Brain Folder Workflow

Keep project context accurate across sessions and agent handoffs using `docs/brain/` as shared repository memory.

## 1. Session start (before editing)
- Read `docs/brain/NOW.md` first to see what finished in the previous session, what is queued next, and any open questions.
- Run `git status` (and inspect recent `git log -n 5 --oneline` when resuming work) before editing any files so you do not overwrite uncommitted changes or repeat completed steps.
- If the work touches unfamiliar modules, skim `docs/brain/architecture.md`, `docs/brain/decisions.md`, `docs/brain/gotchas.md`, and `docs/brain/glossary.md`.
- If `docs/brain/` does not exist yet in this repo, initialize it from this skill's `templates/` folder (`NOW.md`, `decisions.md`, `gotchas.md`, `architecture.md`, `glossary.md`) before creating new tracking files.

## 2. During the session (log decisions and gotchas)
- **Decisions (`docs/brain/decisions.md`):** Whenever a non-trivial or hard-to-reverse choice is made (stack, schema, auth model, deployment, trade-offs), prepend an entry (newest first) with:
  - Date (`YYYY-MM-DD`) and short decision title
  - **Decision:** what was chosen
  - **Why:** the constraint or reasoning behind it
  - **Alternatives considered:** what was rejected and why
- **Gotchas (`docs/brain/gotchas.md`):** Whenever a bug, tool quirk, or trap costs real debugging time, add one concise line describing the symptom and fix so the next session does not hit it again.
- Keep `docs/brain/architecture.md` and `docs/brain/glossary.md` current when system layout or key domain terms change.

## 3. Session end and handoff (update NOW.md last)
- Before finishing or handing off, update `docs/brain/NOW.md` last so it reflects verified state only:
  - **Last session (`YYYY-MM-DD`):** concrete items finished (and how verified) plus anything unfinished
  - **Next up:** ordered, actionable next steps to resume cleanly
  - **Open questions:** blockers or product decisions left for the user or next agent (flag rather than guessing)
- Stage and commit updated `docs/brain/` files together with the related code changes using a clear commit message. Never push to a remote or deploy without explicit user approval.

## 4. Security and secrets rule
- Never put API keys, tokens, passwords, connection strings with credentials, private keys, or personal data into `docs/brain/` files or skill notes — everything in git is readable by anyone with repo access and sent into model context. Reference environment variable names (for example, `DATABASE_URL`) only.

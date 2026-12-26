# NOW — brainstack-templates

Updated: 2026-12-20 (brain rollout; seeded from AGENTS.md + README)

## Current state
- Public MIT templates repo: `templates/` (stacks × five formats),
  `memory/`, `extras/`, root README/FAQ/CONTRIBUTING/CHANGELOG.
  Actively updated Dec 2026 alongside the `brainstack` CLI repo.
- Own brain added 2026-12-20 (`docs/brain/` + append-only AGENTS.md
  pointer), preserve-first. Templates/memory/extras untouched.

## Next steps (verify, in order)
1. Spot-check one stack across all five formats for rule drift.
2. Confirm README links and template paths resolve on github.com.
3. Keep `CHANGELOG.md` current with any user-visible template change.

## Open questions for Dan
- Which stack/format do users actually ask for most?
- Any template that should be retired rather than maintained ×5?

## Audit 2026-12-26 - repo safety sweep (Hermes; branch only, nothing merged)
Branch `feat/repo-safety-2026-12-26`, cut from `origin/main` `9dd71d4` (the merge of PR #3, the 2026-12-21 CI audit). Paste-ready PR body: `docs/drafts/2026-12-26-repo-safety-pr-body.md`.

Verified live from GitHub on 2026-12-26: **public** repo, default branch `main`, 4 branches, 1 open PR - Dependabot only (`#4`, Actions group `actions/checkout 6 -> 7`, check `completed/success`, `mergeable: true`) - 0 open Dependabot alerts, `CI` `completed/success` on `9dd71d4815`, README + `LICENSE` (MIT) + description + 10 topics all present. This is the only in-scope repo that already has a license.

Changed on this branch: `.gitignore` only. It had just `.DS_Store` and `Thumbs.db`; appended cache/scratch patterns (`__pycache__/`, `*.pyc`, `*.pyo`, `node_modules/`, `.venv/`, `scratch/`, `tmp/`, `*.tmp`, `*.bak`, `*.log`) and credential patterns (`.env`, `.env.*`, `*.key`, `*.pem`) so a local run of the validation script or a user's own secrets can never be committed by accident. Verified with `git ls-tree -r main` that no tracked file matches any new pattern, so nothing is hidden or untracked. `templates/`, `memory/`, `extras/`, `CHANGELOG.md`, `README.md` untouched.

Local-checkout note (not a repo change): the clone at `I:/AI/My Projects/brainstack-templates` sits on `7c80a95` and has no `.github/workflows` - it is simply behind `origin/main`, which does have `ci.yml` and `dependabot.yml`. Fast-forward it rather than assuming CI is missing.

Flagged for Dan:
- **Ruleset trial.** This is the only in-scope private-adjacent repo where the rules endpoints actually work (`GET /rulesets` -> `200`, 0 rulesets; branch protection -> `404`). If a force-push/deletion-only ruleset is going to be tried anywhere, try it here first. Payload draft is in the PR body. `pokemon-rips-ships` is the other public repo (also 0 rulesets).
- Stale branches: `add-support-section` and `ci-audit-2026-12-21` are both 5 days old and look merged upstream; deleting them is Dan's call, not this branch's.
- No `LICENSE` question here (MIT already), but confirm MIT is intended for a repo that sells nothing and links to paid BrainStack products.

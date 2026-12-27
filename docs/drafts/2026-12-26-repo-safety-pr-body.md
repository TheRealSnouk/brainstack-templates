# brainstack-templates: .gitignore hardening + verified audit (2026-12-26)

Branch: `feat/repo-safety-2026-12-26` (cut from `main` @ `9dd71d4`). PR into `main`. **Nothing merged by Hermes; Roger reviews, owner approves.**

This is the account's only **public** product repo with a license, so it is also the safest place to trial the branch ruleset proposed below.

## Live state verified from GitHub on 2026-12-26

| Check | Result |
| --- | --- |
| Visibility / default branch | public / `main`, 4 branches |
| Open PRs | 1 - Dependabot only (`#4`). No human PRs. |
| Dependabot alerts | 0 open |
| CI on default branch | `CI` `completed/success` on `9dd71d4815` |
| README / description / topics / license | yes / yes / 10 / **MIT** |
| Rulesets | `GET /rulesets` -> `200`, **0 rulesets**; branch protection -> `404` (none) |

Dependabot PR: `#4` "bump the actions group from 6 to 7 in ./.github" - `actions/checkout 6 -> 7` in `.github/workflows/ci.yml`, group `actions` (`patterns: ['*']`), check `Validate templates` `completed/success`, `mergeable: true`. Safe-minor-for-builds (major version bump of the action, no behaviour change expected).

## Changes

- **`.gitignore` (append only).** Was `.DS_Store` + `Thumbs.db`. Added `__pycache__/`, `*.pyc`, `*.pyo`, `node_modules/`, `.venv/`, `scratch/`, `tmp/`, `*.tmp`, `*.bak`, `*.log`, plus credential patterns `.env`, `.env.*`, `*.key`, `*.pem`. A public repo that ships *example* config files is exactly the place where someone's real `.env` gets committed by accident.
  Verified with `git ls-tree -r main`: no tracked file matches any new pattern, so nothing is hidden or untracked.
- **`docs/brain/NOW.md`:** dated audit section appended; nothing rewritten.

`templates/`, `memory/`, `extras/`, `README.md`, `FAQ.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `LICENSE` untouched.

## Ruleset proposal (draft only - NOT applied here yet)

Recommended trial repo, because the rules endpoints work (public repo) and nothing pushes directly to `main` except the owner and Dependabot merges:

```json
{
  "name": "protect-default-branch",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": ["refs/heads/dependabot/*"] }
  },
  "rules": [
    { "type": "non_fast_forward" },
    { "type": "deletion" }
  ],
  "bypass_actors": [
    { "actor_type": "RepositoryRole", "actor_id": 1, "bypass_mode": "always" }
  ]
}
```

UI equivalent: Settings -> Rules -> Rulesets -> Add. Target `Branches`, Enforce `Active`. Branch inclusion `~DEFAULT_BRANCH`. Tick **Restrict force pushes** (`non_fast_forward`) and **Restrict deletions** (`deletion`). Leave unticked: *Restrict updates*, *Require a pull request before merging*, *Require signed commits*, *Require linear history*, *Require status checks to pass*. `bypass_actors` `RepositoryRole`/`actor_id 1` = Administrators, so owner keeps a recovery path; omit it for no bypass. Applies to the default branch only, so Dependabot and feature branches stay freely pushable and deletable.

## owner decisions

- Whether to apply the ruleset above on this repo as the trial (Hermes will not apply it).
- Confirm MIT is the intended license for a free templates repo that funnels to paid BrainStack products; other in-scope repos still have **no** license at all and license choice remains owner's.
- Stale branches `add-support-section` and `ci-audit-2026-12-21` (both 5 days old, look merged) - delete or keep? Not touched here.

## Rollback

`git revert` of the commits on this branch. The `.gitignore` change is purely additive.

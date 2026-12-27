# Gotchas — brainstack-templates

- **Five-format drift:** editing one format of a stack and not the other
  four silently forks the rules. AGENTS.md says keep them in sync — that
  means same-commit sync, and say so in the commit/PR.
- **Live file vs template file:** root `AGENTS.md` runs this repo;
  `templates/*/AGENTS.md` are products. Copying either over the other is
  a category error that has to be caught in review.
- **Own brain vs template brain:** `docs/brain/` (this repo's memory) vs
  `memory/docs/brain/` (user template). Writing real project state into
  the template ships owner's context to every user.
- **Relative links break on copy:** templates are copied out of this repo;
  links that only resolve inside it will 404 for users. Prefer plain
  paths/instructions inside template files.
- **Frontmatter is format-specific:** Cursor `.mdc` and Copilot files have
  their own headers; a careless sync that overwrites frontmatter breaks
  the tool's parsing even though the prose looks right.
- **CHANGELOG discipline:** user-visible template changes belong in
  `CHANGELOG.md`; `docs/brain/decisions.md` is internal rationale.

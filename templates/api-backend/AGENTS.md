# AGENTS.md: My API Backend

<!-- BrainStack template: API backend (Node / Postgres). Replace every TODO and delete anything that doesn't apply.
     Library: https://github.com/TheRealSnouk/brainstack-templates · Customize in your browser: https://brainstack.pages.dev/generator/ -->

Instructions for AI coding agents working in this repository. Read this fully before making changes.

## Project overview
- **Name:** My API Backend
- **Type:** REST / HTTP API backend
- **What it is:** TODO: one or two sentences: what this API does, who consumes it, and what data it owns.

**Goals**
- TODO: your top 1-3 goals, one per line (e.g. ship v1 auth + CRUD endpoints with integration tests and rate limits)

## Tech stack
- Runtime & framework: TODO: exact versions (e.g. Node.js 22 LTS + Fastify 5 or Express 5 with TypeScript; or Python 3.12 + FastAPI)
- Database & migrations: PostgreSQL TODO: exact version + client/ORM (e.g. PostgreSQL 16 + Drizzle, Prisma, or SQLAlchemy + Alembic)
- Validation & auth: TODO: schema & auth mechanism (e.g. Zod or Pydantic v2; JWT / session cookies / API keys)
- Rate limiting & cache: TODO: e.g. Redis 7 sliding window or `@fastify/rate-limit` / `express-rate-limit`
- Stick to this stack and these versions. If something here looks outdated, say so instead of silently switching.

## Commands
- Install: `npm install` (TODO: update if using pnpm or Python/pip/uv)
- Dev server: `npm run dev` (TODO: confirm entry script and local port)
- Test: `npm test` (TODO: confirm unit/integration test runner and test DB flag)
- Migrate DB: `TODO: e.g. npm run db:migrate` (never run destructive resets without confirmation)
- Lint & typecheck: `TODO: e.g. npm run lint && npm run typecheck`

## How to work with me
- Write clean, readable code with short comments where intent is not obvious. Summarize changes briefly.
- Before a big change, outline the plan in a few bullets and wait for my OK.
- If you are unsure about an API, version, or file, say so and check instead of guessing.

## Always
- Enforce auth and ownership/role authorization on every non-public route before reading or mutating data (list public routes explicitly)
- Validate path params, query strings, headers, and request bodies at the handler boundary with a strict schema; reject unexpected fields
- Return one consistent JSON error format (e.g. `{ "error": { "code", "message", "requestId" } }`) with accurate HTTP status codes (`400`/`422`, `401`, `403`, `404`, `429`, `500`), never stack traces or SQL messages
- Apply rate limiting on auth, write, and expensive endpoints and verify `429` responses include `Retry-After`
- Put every schema change in a new forward-only versioned migration file; never edit an already-applied migration
- Add integration tests for every new or modified endpoint (happy path, invalid input, missing/wrong auth, and rate limit) and keep a `/health` readiness check

## Never
- Do not hardcode API keys, JWT secrets, DB passwords, or signing keys; read them from environment variables and fail fast at startup if required vars are missing
- Do not concatenate or interpolate user input into raw SQL or shell commands; use parameterized queries only
- Do not run destructive migrations (`DROP`, `TRUNCATE`), touch production data, or log `Authorization` headers, tokens, cookies, or PII

## Deployment
- **Target:** TODO: e.g. Railway, Render, Fly.io, Google Cloud Run, or Docker Compose
- Verify required environment variables exist and run pending database migrations cleanly during deploy; keep debug/admin endpoints private or auth-gated

## Security rules
- Never write secrets (API keys, tokens, passwords) into code, docs, logs, or commits. Use environment variables and keep `.env` in `.gitignore`.
- Ask before running destructive commands (deleting files, `git reset --hard`, force-push, dropping data).
- Ask before adding new dependencies, services, or paid APIs.
- Treat all user input as untrusted: validate schemas, payload size limits, and permissions.
- Do not log or commit personal data.

## Memory and backup
- Project knowledge lives in `docs/brain/` (architecture, glossary, gotchas). Read it before big changes and keep it current.
- Record important decisions in `docs/brain/decisions.md` as: date, decision, why, alternatives considered, and log costly bugs in `docs/brain/gotchas.md`.
- At the end of each session, update `docs/brain/NOW.md` with: what was done, what is next, open questions. Read it at the start of every session.
- When I correct the same mistake twice, propose a new rule for this file.
- Commit after each working step with a clear message so any change can be rolled back.
- Never push to a remote or deploy without my explicit OK.

## Definition of done
- Unit and integration tests pass (including auth, validation, error format, and `429` paths) and lint/typecheck are clean.
- Migrations run cleanly from a fresh DB without modifying applied migration files.
- The change does what was asked and nothing more.
- Docs (`NOW.md`, `decisions.md`, API docs) and this file are updated if behavior or rules changed.

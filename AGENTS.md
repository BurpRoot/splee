# AGENTS.md

Splee: open-source AI SDR / cold email platform (AGPL-3.0). You paste a website; a Claude agent researches it, finds companies and decision makers, writes personal cold emails, sends them from your own mailboxes, reads replies over IMAP and auto-answers interested leads. Functional clone of explee.com.

## Layout

- `backend/` — Rust (Axum 0.8, sqlx, Postgres). One process runs the API **and** all background workers (agent queue, sender, IMAP poller, warmup, autopilot, digests).
- `backend/migrations/` — numbered SQL migrations (append-only). `backend/src/models.rs` — Rust row types.
- `backend/vendor/claude-agent-sdk-rs` — vendored crates.io 0.6.4 SDK with two local patches (a Cargo workspace member; CI tests it).
- `frontend/` — Next.js 16 App Router, React 19, Tailwind 4, pnpm. Proxies `/api/*` to the backend so the session cookie is same-origin.
- `extension/` — browser extension (Chrome/Edge/Firefox), plain JS, `node --test`.
- `integrations/` — Zapier, Make and n8n apps. `deploy/` — systemd units, Cloudflare unsubscribe worker.
- `SPEC.md` — canonical spec: endpoints, data contract, agent pipeline, workers. `CONTRIBUTING.md` — conventions. Read the relevant SPEC.md section before changing an endpoint, agent kind or worker.

## Commands

```sh
docker compose up -d                                  # Postgres on 127.0.0.1:55432 (dev only)
(cd backend && cargo run)                             # API on 127.0.0.1:8787, runs migrations on start
(cd frontend && pnpm install && pnpm dev)             # app on http://localhost:3333

# CI checks — run before a PR:
(cd backend && cargo clippy --all-targets -- -D warnings && cargo test && cargo test -p claude-agent-sdk-rs --lib)
(cd frontend && pnpm lint && pnpm typecheck)

# Postgres tests that cargo test skips (creates/drops throwaway DBs — never point at real data):
(cd backend && DATABASE_URL=postgres://splee:splee@127.0.0.1:55432/postgres cargo test -- --include-ignored)

# Only when you changed extension/ (CI doesn't run these):
(cd extension && npm install && npm test)
```

## Hard rules

- **Data contract:** `backend/migrations/`, `backend/src/models.rs` and `frontend/src/lib/types.ts` are the schema contract — change all three together.
- **Migrations are append-only.** Add the next numbered file; never edit one already on `main`.
- **Never run `cargo fmt` over the tree.** The backend isn't rustfmt-formatted and uses long lines on purpose — match the surrounding code.
- **Agent work goes through `agent::enqueue(...)` from routes.** Never call Claude inside a request handler (exceptions: support chat, website chat).
- **SQL uses sqlx runtime queries** (`sqlx::query_as::<_, T>(...)`), so no live database is needed to build.
- **Next.js 16 has breaking changes.** Check `frontend/node_modules/next/dist/docs/` before relying on an API you remember.
- **Update SPEC.md** when you change an endpoint, the agent pipeline or a worker.

## API and data conventions

- JSON in/out; errors are `{ "error": "message" }` with a meaningful status (`backend/src/error.rs`).
- Money is micro-dollars (`*_micros`, 1 USD = 1_000_000). Timestamps RFC 3339. IDs UUIDs.
- Paginated lists return `{ "items": [...], "total": n }` (`?page=1&per_page=50`, 1-based); small fixed lists return a bare array.
- Auth: session cookie `splee_session` via the `Auth` extractor (`backend/src/auth.rs`); `Auth::project(db, id)` checks org ownership; admin routes call `auth.require_admin()`. Public API v1 uses `Authorization: Bearer splee_...` (`ApiKeyAuth`).

## Gotchas

- **Every backend process runs the workers.** Run one backend per database. `SENDING_ENABLED=false` only stops the senders — a second backend would still poll mailboxes and run agents. Never point a dev backend at a database with live campaigns; Splee sends real email.
- The agent runs the local `claude` CLI through the vendored SDK, in a temp directory without your Claude settings; model and limits come from `backend/.env` (`AGENT_MODEL`, `AGENT_CONCURRENCY`, …).
- Frontend `API_URL` is baked in at `next build` time, so set it when building, not starting.
- Commit/PR titles follow Conventional Commits and describe what the user gets, not what you edited; PRs are squash-merged, one change per PR.

# AGENTS.md

Node 26 + TypeScript incident-lab shop (Russian UI). This repo is the **target application** for an incident-fixing exercise, not the agent implementation. Baseline traffic intentionally produces failures; the shipped tests pass on `main` and do not cover every defect. Functional contract: README section «Поведение приложения».

## Commands

- Full gate (same as CI): `mise install` once, then `mise run setup`, `mise run check`.
- `make check` is weaker than `mise run check`: it only runs `pnpm lint` + `pnpm test` and skips knip, stylelint, hadolint, typos, markdown/link and action linting.
- `pnpm lint` = `tsc --noEmit` -> `oxlint .` -> `oxfmt --check .`. Format with `pnpm format` or `mise run fix`.
- Fast loop: `pnpm test`. One test: `pnpm exec vitest run tests/application.test.ts -t "name"`.
- Docker flow (no host Node needed): `make up`, `make traffic`, `make events`, `make down`, `make reset`.
- Host server: `pnpm start` (port 8080). Set `DATA_DIR`, `PORT`, `RELEASE`, `RUN_ID` for isolated runs.
- The Makefile assumes a POSIX shell (`id -u`, `mkdir -p`); on Windows use WSL/Git Bash or call `docker compose` directly.

## Toolchain quirks

- There is **no build step and no bundler**. Node 26 executes `.ts` directly via type stripping.
- Relative imports must include the `.ts` extension. `erasableSyntaxOnly` is enabled: no enums, namespaces, or constructor parameter properties.
- `public/*.js` is served verbatim as browser ESM. Static files are allowlisted in the `assets` map in `src/server.ts`; add new files there.
- SQLite is built into Node (`node:sqlite`); no DB server. Schema and seed run on startup with `CREATE TABLE IF NOT EXISTS` / `INSERT OR IGNORE`; there are no migrations. Delete `var/shop.sqlite` or run `make reset` to reseed.
- pnpm 12 with a committed lockfile; use `--frozen-lockfile` in setup/CI.

## Layout

- `src/server.ts` — single `node:http` entrypoint: routes, static assets, request IDs, error capture. `/__test__/error` exists only when `ENABLE_TEST_ERROR=1` (used by tests).
- `src/store.ts` — SQLite access, schema, seed data, order count.
- `src/search.ts`, `src/cart.ts`, `src/checkout.ts` — domain logic.
- `src/telemetry.ts` — official Sentry SDK with a **file transport**. The DSN is a dummy and no Sentry account/network is involved. The `Dedupe` integration is disabled on purpose.
- `scripts/traffic.ts` — load generator; it imports `searchUrl` from `public/api.js`, so the browser and loader share one search URL contract.
- `tests/application.test.ts` — spawns the real server on `PORT=0` with a temporary `DATA_DIR`, then asserts on HTTP responses and JSONL logs.

## Logs and verification

- `var/` is gitignored and bind-mounted into the container. Use **one process per `DATA_DIR`**.
- Files: `events.jsonl` (parsed SDK events), `envelopes.jsonl` (raw envelopes), `requests.jsonl` (all HTTP requests), `shop.sqlite`. Correlate by `release`, `tags.run_id`, and `requestId` / `tags.request_id`. `/health` requests are not logged.
- `make events` prints events; filter with `FILTER_RUN_ID` / `FILTER_RELEASE`.
- To prove a fix, commit first, run with `RELEASE=$(git rev-parse HEAD)` and a fresh `RUN_ID`, then replay `make traffic`. An open PR does not prove the fixed build is running; `RELEASE=local` is only for demos.
- `make reset` removes only the lab database and logs, not the repo.

## Conventions

- Conventional commit messages are enforced by commitlint; PR titles are checked too (squash merge).
- Money is stored and calculated as integer kopecks.
- Never put model keys or GitHub tokens into the app's Compose or Actions; publishing credentials belong to the separate agent component.

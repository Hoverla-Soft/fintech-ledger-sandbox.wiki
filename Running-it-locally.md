# Running it locally

## Prerequisites

| | |
|---|---|
| Node.js | 22 or newer |
| pnpm | 10.31+ (the repo pins it via `packageManager`) |
| Docker | A running daemon — PostgreSQL runs in a container, and the integration tests start their own |

## Get it up

```bash
git clone https://github.com/Hoverla-Soft/fintech-ledger-sandbox.git
cd fintech-ledger-sandbox

pnpm install
pnpm db:start        # PostgreSQL 18 via Docker Compose
pnpm db:migrate      # apply migrations
pnpm dev             # everything, in watch mode
```

| | |
|---|---|
| Console | <http://localhost:3001> |
| API | <http://localhost:3000> |
| OpenAPI reference | <http://localhost:3000/api-reference> |

Sign up with any email — no verification in the sandbox — create an organization, then
**Sandbox → Run scenarios** to seed a working ledger. From there, the
[live demo walkthrough](Live-demo-walkthrough) applies verbatim.

> Devtools badges appear only under `pnpm dev`. Production builds hide them.

## Environment

Validated at import with a schema, so a misconfigured process fails at startup rather than at first
request.

**`apps/server/.env`**

| Variable | |
|---|---|
| `DATABASE_URL` | Postgres connection string |
| `BETTER_AUTH_SECRET` | **Minimum 32 characters.** Anything shorter fails validation at boot |
| `BETTER_AUTH_URL` | The server's *own* public origin |
| `CORS_ORIGIN` | The **web console's** origin. Trailing slashes are stripped automatically |
| `NODE_ENV` | `development` (default), `production`, or `test` |
| `PORT` | Optional; the platform usually injects it |
| `LOG_LEVEL` | Optional; `debug` locally, `info` in production |

**`apps/web/.env`**

| Variable | |
|---|---|
| `VITE_SERVER_URL` | The API's origin — **inlined at build time**, so changing it needs a rebuild, not a restart |

### The CORS trap

`CORS_ORIGIN` is compared **byte-for-byte** against the browser's `Origin` header, by both the CORS
middleware and the auth library's trusted-origins check. An `Origin` header never carries a trailing
slash, so a configured `https://app.example.com/` matches nothing — and the failure mode is that the
response comes back with no `Access-Control-Allow-Origin` header at all, no server-side error, and
no hint in any log. The schema normalizes it for exactly that reason.

## Commands

| | |
|---|---|
| `pnpm dev` | Everything in watch mode |
| `pnpm dev:web` / `pnpm dev:server` | One app |
| `pnpm build` | Build all |
| `pnpm lint` | Biome — lint **and** format check, one root-level pass. Warnings fail |
| `pnpm lint:fix` | Apply safe fixes |
| `pnpm check-types` | TypeScript across every workspace |
| `pnpm test` | All suites |
| `pnpm test:e2e` | Playwright, real browser (Postgres must already be up) |

### Database

| | |
|---|---|
| `pnpm db:start` / `db:stop` / `db:down` | The Docker container |
| `pnpm db:generate` | Create a migration from schema changes |
| `pnpm db:migrate` | Apply migrations — **the migration of record** |
| `pnpm db:push` | Throwaway local iteration only. Never the migration of record |
| `pnpm db:studio` | Browse the database |

## Testing

| Suite | Needs Docker? | What it is |
|---|---|---|
| `packages/core` | No | Pure domain — money arithmetic, balanced transactions, the funds rule |
| `apps/web` | No | Component and unit tests in a DOM environment |
| `apps/server` | No | App composition, headers, probes, redaction |
| `packages/db` | **Yes** | Integration against real PostgreSQL via Testcontainers |
| `packages/api` | **Yes** | Integration — the real router against a real database |

**779 tests, all green.** The database and API suites start and migrate their own PostgreSQL 18
container per suite. They are not mocked, and the concurrency and immutability tests would be
meaningless if they were: they issue genuinely simultaneous writes, and genuinely forbidden SQL
statements, and assert what the database does.

Those two suites are marked uncacheable on purpose. A Testcontainers run is not a pure function of
its source inputs — Docker availability and applied migrations are environmental — so a cached
"pass" could be replayed for a run that never started a container.

Each test file creates its own uniquely named user and organization, so there is no shared reset,
files are order-independent, and running the suite twice against the same database is safe.

## The full quality gate

The same commands CI runs:

```bash
pnpm audit --audit-level=high
pnpm lint
pnpm check-types
pnpm test
pnpm build
node .claude/scripts/migration-integrity-guard.js --check
```

That last one checks the migration journal against what is on disk — an edited or reordered
migration fails loudly rather than diverging silently between machines.

> ⚠️ **CI is not currently running.** It has run — thirteen times, seven of which executed the
> full five-step suite and passed. Every run since **2026-08-16 21:03 UTC** dies at zero steps
> with *"the job was not started because your account is locked due to a billing issue"*, for
> every account including Dependabot, while both billing pages show nothing owed. A stuck flag,
> not a debt. The workflow itself is proven good.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Every browser request fails CORS, nothing in the logs | `CORS_ORIGIN` does not byte-match the console's origin |
| Server exits immediately at startup | Environment validation failed — the message names the variable. Check the 32-character secret |
| `packages/db` or `packages/api` tests fail to start | Docker daemon is not reachable |
| Console can reach the API but calls 404 | `VITE_SERVER_URL` is baked in at build time — rebuild, do not just restart |
| Port 3000 or 3001 already taken | Another process holds it; set `PORT` and adjust `CORS_ORIGIN` and `VITE_SERVER_URL` to match |

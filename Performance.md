# Performance

Real numbers from a reproducible harness, not claims. Every figure was produced by
[`scripts/bench/run.mjs`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/scripts/bench/run.mjs),
which sets up its own throwaway user, organization, and seeded ledger, then measures the running
API over HTTP. The whole run takes about three minutes and anyone can repeat it.

---

## Two framing decisions

**Writes are reported as latency, not throughput.** This ledger rate-limits its write surface on
purpose — 30 writes/min per user, 60/min per organization — because a write takes row locks on the
organization's accounts and an uncapped burst converts directly into pool exhaustion. Benchmarking
"transfers per second" against our own limiter would be theatre. The honest write questions are:
how fast is one transfer, and how fast is its idempotent replay.

**The 429 is demonstrated, not hidden.** The harness deliberately exhausts the budget and asserts
the error contract clients are promised.

## Environment

| | |
|---|---|
| Hardware | Apple M3, 8 cores, 16 GB |
| Runtime | Node v26, Darwin |
| Database | PostgreSQL 18 in Docker |
| Topology | Client, API, and Postgres on one machine over loopback |
| Dataset | The seeded demo ledger — 6 accounts and the demo scenarios — plus the transfers the run itself posts |

## Reads under concurrent load

Ten-second load runs with a warm-up. Every request in the authenticated rows pays the full cost:
session lookup, membership verification against the database (tenancy is checked per request, never
cached away), input validation, the org-scoped query, and validated output.

**Zero non-2xx responses in every run** — asserted by the harness, not eyeballed.

| Endpoint | Connections | Req/s | p50 | p97.5 | p99 |
|---|---|---|---|---|---|
| Health baseline — no session, no DB | 10 | 21 207 | 0 ms | 1 ms | 1 ms |
| Health baseline — no session, no DB | 50 | 21 831 | 2 ms | 3 ms | 4 ms |
| `accounts.list` (limit 50) | 10 | 3 085 | 3 ms | 4 ms | 4 ms |
| `accounts.list` (limit 50) | 50 | 2 885 | 16 ms | 21 ms | 24 ms |
| `transactions.list` (limit 20, joined postings) | 10 | 1 288 | 7 ms | 10 ms | 13 ms |
| `transactions.list` (limit 20, joined postings) | 50 | 1 241 | 39 ms | 51 ms | 67 ms |
| `dashboard.summary` (cross-account aggregation) | 10 | 1 869 | 5 ms | 7 ms | 9 ms |
| `dashboard.summary` (cross-account aggregation) | 50 | 1 753 | 27 ms | 43 ms | 56 ms |

**Reading this table.** The gap between the 21 000 req/s baseline and the ~3 000 req/s
authenticated rows is the price of doing tenancy honestly — session and membership verification on
every single request, with no caching, so that revocation takes effect immediately. That is a
deliberate trade, and this is what it costs.

Throughput holds essentially flat from 10 to 50 connections, because the work is database-bound:
added concurrency buys queueing, not speed. Latency degrades predictably and stays double-digit
milliseconds at p99.

## Writes: fresh post versus idempotent replay

Sequential single-client requests posting a balanced two-leg transfer. A fresh post runs the full
pipeline — domain validation, ordered row locks, funds check, posting insert, audit record, and a
re-read so the response matches what a subsequent `get` would return. A replay, with the same key
and payload, must skip the posting entirely.

| Operation | n | p50 | p95 | max |
|---|---|---|---|---|
| Fresh transfer post | 29 | 4.91 ms | 12.32 ms | 17.95 ms |
| Idempotent replay | 28 | 2.87 ms | 4.55 ms | 4.94 ms |

The harness asserts `replayed: false` on every fresh post and `replayed: true` on every replay, so
the numbers provably measure the path they claim to.

The replay path being roughly 40 % faster **and tightly bounded** — a maximum of 4.94 ms against
17.95 ms — is the [idempotency design](Idempotency-and-retries) showing up in the latency profile. A
replay is a lookup, not a posting.

## The 429, demonstrated

After the per-user budget is spent, the next write returns the documented contract — a
machine-readable reason, never a string to parse out of a message:

```json
{
  "code": "TOO_MANY_REQUESTS",
  "status": 429,
  "message": "Too many write requests. Retry shortly.",
  "data": {
    "reason": "rate_limited",
    "scope": "user",
    "limit": 30,
    "retryAfterSeconds": 60
  }
}
```

The per-user limit trips before the per-organization one by design: one admin cannot burn a whole
organization's budget.

---

## Honest caveats

- **Loopback topology.** No network between client, API, and database. These numbers measure the
  application, not a deployment. Add your infrastructure's round-trip time.
- **Small dataset.** A seeded demo ledger, not millions of rows. Reads are indexed and
  cursor-paginated, but large-table behaviour is not demonstrated here.
- **Small write sample.** n ≈ 29 per class — the rate budget bounds how many writes one honest run
  may make. Percentiles at this n are indicative, not statistical.
- **In-process rate limiter.** Correct for this single-process sandbox; a multi-replica deployment
  would swap the store.

## Reproduce it

```bash
pnpm install && pnpm db:start && pnpm db:migrate

# terminal 1 — API on a dedicated port
cd apps/server && PORT=3010 BETTER_AUTH_URL=http://127.0.0.1:3010 \
  CORS_ORIGIN=http://127.0.0.1:3011 pnpm exec tsx src/index.ts

# terminal 2 — full run (~3 min)
node scripts/bench/run.mjs
```

The harness aborts loudly on any setup failure, any non-2xx during load, or any broken assertion. A
partially valid run cannot silently produce a table.

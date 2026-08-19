# Security

The money is fake. The discipline is not.

Every control below is either enforced in code you can open, proven by a test you can run, or
honestly marked ⚠️. The
[full checklist](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/showcase/security.md)
links each row to its exact enforcement point and its exact proof; this page is the readable
summary.

To report a vulnerability, see
[SECURITY.md](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/SECURITY.md).

---

## Identity and access

| | |
|---|---|
| **Sessions** ✅ | Better Auth, email + password. Cookies are `httpOnly` and `secure`; trusted origins pinned to the one configured origin. `SameSite=None` because the console is a separate origin from the API |
| **Authorization** ✅ | A procedure ladder — public → authenticated → org-scoped → admin → direct-post. The rung a procedure sits on *is* its access-control decision, so there is no permission check inside a handler for anyone to forget |
| **Tenant isolation** ✅ | Four layers. See [Multi-tenancy](Multi-tenancy) |
| **Maker-checker** ✅ | With it on, *every* direct balance change is refused and audited — create, reverse, exchange, seed, and reset. They share a ladder rung rather than each calling a guard, because the first version was a per-handler helper and **three handlers did not call it** |
| **Disabling the control is auditable** ✅ | Toggling maker-checker writes its own audit entry naming the actor and direction, so flip-off → post → flip-on is visible. Before that it left an ordinary posting row, indistinguishable from a posting in an organization that never required approval |

That maker-checker note is worth dwelling on, because it is the sort of hole that survives review.
The three handlers that skipped the guard were `reverse` (reversing a reversal is permitted, so one
admin could drive an account 100 → 0 → 100 → 0 → 100), `seed` (a value faucet — two runs took an
account from 1 500 to 3 000), and `reset` (zeroed every account in the organization). All three were
demonstrated against a real database before being fixed structurally.

## Input and output

| | |
|---|---|
| **Validation** ✅ | Every procedure declares a schema — UUID ids, bounded strings, decimal-string amounts, at most 100 legs. Contract failures are a `400`, never a `500` |
| **Body size** ✅ | 1 MB cap applied *before* parsing. The leg-count bound only runs after the body is buffered, so without this the limit described what was accepted, not what was read |
| **SQL injection** ✅ | Everything goes through the query builder; the few raw fragments are tagged templates whose interpolations become bound parameters. No query is built by string concatenation |
| **Errors leak nothing** ✅ | Messages are fixed strings, never interpolated with the offending id, balance, or driver error. One translation point maps typed domain errors to HTTP; unexpected `5xx` return generic bodies |
| **Enumeration resistance** ✅ | "Missing" and "another tenant's" return byte-identical `404`s. Naming a nonexistent organization and naming a real one you are not in return identical `403`s |
| **Rate limiting** ✅ | 60 writes/min per organization, 30/min per user, keyed by the verified organization and user — never a forgeable IP or header. Applied *after* the role check, so a rejected viewer cannot spend the quota |

## Data integrity

| | |
|---|---|
| **Idempotent writes** ✅ | A `UNIQUE` constraint decides, not a pre-check. See [Idempotency and retries](Idempotency-and-retries) |
| **Ledger immutability** ✅ | Database triggers reject `UPDATE`, `DELETE`, **and** `TRUNCATE` on postings. Not bypassable by privileged SQL |
| **Audit trail** ✅ | Every posted transaction audited inside the same commit; every rejection — including pre-persistence validation failures and idempotency conflicts — recorded in its own transaction so a rollback cannot erase it |
| **Reserved key namespace** ✅ | A caller-chosen idempotency key starting with `approve:` is refused, because pre-burning one would permanently block a pending transfer from ever being approved |

## Transport and operations

| | |
|---|---|
| **Security headers** ✅ | `nosniff`, `X-Frame-Options`, `Referrer-Policy: no-referrer`, `Cross-Origin-Resource-Policy: same-origin`, `X-Powered-By` removed. **CSP is `default-src 'none'`** over the JSON surface — which needs no subresources at all — plus `frame-ancestors`, `base-uri`, and `form-action` at `'none'`. HSTS **only** in production, because a header claiming HTTPS-only from a plain-http local origin is a lie waiting to be copied into a real config |
| **CORS** ✅ | One origin from validated environment config, credentials on, methods restricted. The schema strips trailing slashes so the value byte-matches the browser's `Origin` header |
| **Secrets** ✅ | Environment validated at import — the auth secret must be ≥ 32 characters, the database URL is required, URLs are type-checked. A misconfigured process fails at startup, not at first request |
| **Structured logging** ✅ | pino, one JSON line per event, per-request correlation ids, **redaction configured on the logger** rather than left to call sites |
| **Graceful shutdown** ✅ | Stop accepting, drain in-flight, close idle sockets, *then* end the pool — in that order, because closing the pool first would fail the very requests the drain exists to protect. Idempotent, with a force-exit so a stuck drain cannot outlive the platform's grace window |
| **Liveness vs readiness** ✅ | `/` answers without touching anything; `/ready` runs a real query and returns `503` when it fails, naming no host, port, or credential |

### The logging bug worth knowing about

The ORM's query error carries `query` and `params` as own enumerable properties, and pino's default
error serializer emits every own enumerable property. The auth library's adapter binds session
tokens and password hashes.

So before redaction was extended to those two paths, **any failing statement logged them**. It is
now covered by a test that asserts a failed query's bound parameters are redacted — and the
behaviour was verified empirically against the actual pino version rather than assumed from docs.

---

## Honestly outstanding ⚠️

| | |
|---|---|
| **Rate-limit counters are in-process** | They reset on restart and are not shared across replicas, so two instances make the effective ceiling 120/min per organization rather than 60. Deliberate: a shared store means a new declared dependency and an operational component a single-process sandbox has no other use for. Real before any multi-replica deployment |
| **A privileged Postgres role can disarm the immutability triggers** | `DISABLE TRIGGER` and `session_replication_role = replica` both bypass them. Nothing yet owns provisioning an application role that lacks `ALTER TABLE`. Requires database credentials, which is already a declared out-of-scope threat — but it is the one real hole in invariant 8 |
| **`request_hash` carries no version tag** | If the canonicalization ever changes, every stored hash mismatches and honest retries become `409`s with nothing to diagnose it. Cheap to fix now, expensive after the format moves |
| **CI is not currently running** | It has run — thirteen times, seven of which executed the full five-step suite and passed. Every run since **2026-08-16 21:03 UTC** dies at zero steps: *"the job was not started because your account is locked due to a billing issue"*, for every account including Dependabot, while both the organization and personal billing pages show nothing owed. A stuck flag rather than a debt, and only GitHub Support can clear it |

### Closed since this page was first written

Each of these was on the list above and is now enforced in code, with the thing that closed it named:

| | |
|---|---|
| Rate-limit response headers | A `429` carries `Retry-After` and three `RateLimit-*` headers, CORS-exposed so the cross-origin console can read them |
| Database pool bounds | `statement_timeout` 10s, `idle_in_transaction_session_timeout` 30s, 5s connection timeout |
| Balance overflow | A typed `BalanceLimitExceeded`, not an unaudited `500` |
| Approval queue paging | Cursor-paginated instead of truncating at 100 rows |
| Operations runbook | Written against the real deployment, no placeholders; rollback and backup restore labelled untested, because they are |
| Docs page under CSP | The suspicion was right — a browser load blocked 14 webfonts from `fonts.scalar.com`, because `font-src` falls back to `default-src` and so a policy that read as complete refused every face. Fixed, scoped to that path and host alone, and re-verified in a browser |
| No row-level security | Migration `0008` — an unprivileged role the application drops into per transaction, with an unscoped query matching no rows rather than every tenant's |
| Maker-checker enforced client-side only | Every direct balance change now sits on a shared `directPostProcedure` rung |

---

## Threat model

**Defended:** the properties a ledger must never lose — balance integrity, tenant isolation,
idempotency, an unerasable audit trail — against any caller of the API, **including a hostile
authenticated one**.

**Not defended, by decision:**

- **A compromised host or database credential.** Direct SQL access bypasses the API middleware
  entirely. What survives is the composite foreign keys, the immutability triggers, and row-level
  security for any caller connecting as the unprivileged role. A recorded boundary, not an oversight.
- **Network-layer denial of service.** Rate limiting is keyed by verified identity, which by design
  means unauthenticated traffic is never rate-limited here. That is a job for infrastructure in
  front of the process, which a single-process sandbox does not have.
- **Real-money threats.** No PCI scope, no encryption-at-rest requirement, no payment data. The
  cross-origin cookie posture is tuned for a demo console and would need revisiting — alongside
  the ⚠️ rows above — before anything resembling production.

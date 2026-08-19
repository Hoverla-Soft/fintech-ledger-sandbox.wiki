# API guide

**Live reference:**
<https://api-fintech-ledger-sandbox.up.railway.app/api-reference> — generated from the same schemas
that validate real requests, so it cannot drift from the API it documents.

Two surfaces, one router:

| Surface | Base path | For |
|---|---|---|
| Typed RPC | `/rpc` | The console, and any TypeScript client that wants end-to-end inference |
| OpenAPI | `/api-reference` | Everyone else — plain HTTP/JSON, with a browsable reference at the same path |

Both are the *same router*. The machine-readable spec is at
[`/api-reference/spec.json`](https://api-fintech-ledger-sandbox.up.railway.app/api-reference/spec.json).

Every operation is a `POST` to `{base}/{namespace}/{procedure}` — for example
`POST /api-reference/transactions/create`. RPC-style naming, deliberately: these are operations on a
ledger, not resources with a REST lifecycle, and `POST /transactions/reverse` says what it does
better than any verb-on-noun mapping would.

Authentication is a session cookie from Better Auth (`/api/auth/*`). Sign in, keep the cookie, send
it.

---

## The procedure list

The rung each procedure sits on **is** its access-control decision — there is no permission check
buried inside a handler.

| Rung | Requires |
|---|---|
| `orgProcedure` | A session with a verified membership in the active organization. Readers included |
| `adminProcedure` | The above, plus the `admin` role, plus a write rate-limit budget |
| `directPostProcedure` | The above, **plus** the organization's maker-checker gate being off |

### Accounts

| Procedure | Rung | |
|---|---|---|
| `accounts.list` | org | Cursor-paginated |
| `accounts.get` | org | |
| `accounts.postings` | org | One account's posting history |
| `accounts.create` | admin | |
| `accounts.deactivate` / `accounts.reactivate` | admin | Accounts are deactivated, never deleted |

### Transactions

| Procedure | Rung | |
|---|---|---|
| `transactions.list` | org | Cursor-paginated, filterable |
| `transactions.get` | org | Includes the full journal |
| `transactions.create` | direct-post | Post a balanced set of legs |
| `transactions.reverse` | direct-post | Mirror a posted transaction |
| `transactions.exchange` | direct-post | Cross-currency, as two linked single-currency transactions |

### Assurance and administration

| Procedure | Rung | |
|---|---|---|
| `reconciliation.verify` | org | Recorded vs. computed balance for every account |
| `audit.list` / `audit.rejections` | org | Every attempt; rejections are a filtered view of the same table |
| `dashboard.summary` | org | Cross-account aggregation |
| `session.context` | org | `{ userId, orgId, role }` from the same resolution every write is authorized by |
| `settings.get` | org | |
| `settings.setRequireTransferApproval` | admin | Toggling it is itself audited |
| `approvals.listPending` | org | |
| `approvals.submitPending` / `approve` / `reject` | admin | |
| `sandbox.seed` / `sandbox.reset` | direct-post | Both go through the real write path |

---

## Posting a transfer

The write endpoint takes a **balanced array of postings**, not a
`{ source, destination, amount }` transfer shape.

That is deliberate. The postings array maps one-to-one onto the domain's transaction model, so the
published rejections (`too_few_postings`, `unbalanced_transaction`) stay reachable and meaningful. A
transfer shape would make them structurally impossible to trigger — and would make a three-leg fee
split a special case rather than the ordinary thing it is.

```jsonc
// POST /api-reference/transactions/create
{
  "idempotencyKey": "payout-2026-08-19-0001",   // yours; see below
  "currency": "USD",
  "description": "Marketplace payout — order 4417",
  "postings": [
    { "accountId": "…seller…",   "direction": "debit",  "amount": "950.00" },
    { "accountId": "…fees…",     "direction": "debit",  "amount": "50.00"  },
    { "accountId": "…operating…", "direction": "credit", "amount": "1000.00" }
  ]
}
```

Rules the server enforces, in this order:

1. **Schema.** UUID ids, bounded strings, decimal-string amounts, at most 100 legs.
2. **Domain.** At least two legs, all one currency, every amount positive, debits equal credits.
   Failing here is a `422` — **and it is audited** before the error is returned.
3. **Idempotency.** The key is reserved by a `UNIQUE` constraint.
4. **Funds.** Checked inside the row lock; a `normal` account may not go negative.

The response carries the transaction, its postings, the resulting balances, and a `replayed` flag.
It is byte-identical to what `transactions.get` returns for the same transaction — the handler
re-reads after writing, so callers never have to reconcile two shapes of the same thing.

### Amounts

Strings, in the currency's major unit, with no more precision than the currency has: `"10.00"` for
USD, `"10"` for JPY, `"10.000"` for BHD. They are parsed into integer minor units immediately and
stay integers everywhere. Excess precision is rejected rather than rounded.

### The idempotency key

Yours to choose, unique per organization, and **the same across retries of the same request**.
Derive it from the business event — an order id, a payout batch line — not from a fresh UUID per
attempt. A new UUID on each retry is exactly how double-posting happens.

Keys beginning with `approve:` are reserved by the server and will be refused; see
[Idempotency and retries](Idempotency-and-retries) for why that matters.

---

## Errors

The envelope is oRPC's, unmodified:

```json
{
  "code": "UNPROCESSABLE_CONTENT",
  "status": 422,
  "message": "Insufficient funds.",
  "data": { "reason": "insufficient_funds" }
}
```

**Switch on `data.reason`. Never parse `message`.**

`message` is a fixed string per branch, never interpolated with the offending id, balance, or
driver error — an echoed-back account id would confirm to someone probing another tenant that their
id was well-formed. `reason` is the stable contract; values may be added, but not renamed without a
client change.

### Every reason

| `reason` | Status | Meaning |
|---|---|---|
| *(none)* | 401 | No session |
| `no_active_organization` | 403 | Signed in, but no organization selected |
| `not_a_member` | 403 | Not a member of that organization — **or it does not exist** |
| `insufficient_role` | 403 | Action needs `admin`, caller is `viewer` |
| `approval_required` | 403 | Maker-checker is on; submit through the approvals queue |
| `rate_limited` | 429 | Write budget exhausted. Carries `scope`, `limit`, `retryAfterSeconds` |
| `account_not_found` | 404 | Missing **or** another organization's — identical either way |
| `transaction_not_found` | 404 | Same |
| `account_inactive` | 422 | |
| `account_name_taken` | 409 | |
| `idempotency_conflict` | 409 | Same key, different payload |
| `already_reversed` | 409 | Enforced by a unique index, not a read-then-write check |
| `insufficient_funds` | 422 | A `normal` account would go negative |
| `currency_mismatch` | 422 | Legs disagree on currency |
| `unsupported_currency` | 422 | Not on the known-exponent allowlist |
| `invalid_amount` / `non_positive_amount` | 422 | |
| `too_few_postings` | 422 | Fewer than two legs |
| `unbalanced_transaction` | 422 | Debits ≠ credits |
| `invalid_cursor` | 400 | Malformed pagination cursor |

Schema-validation failures return a standard `400` with issue details.

## Rate limits

**60 writes/minute per organization, 30/minute per user.** Keyed by the server-verified
organization and user — never by an IP or a header a caller controls.

The per-user limit trips first by design, so one admin cannot burn an entire organization's budget.
The limiter runs *after* the role check, so a rejected viewer cannot spend the quota either.

```json
{
  "code": "TOO_MANY_REQUESTS",
  "status": 429,
  "data": {
    "reason": "rate_limited",
    "scope": "user",
    "limit": 30,
    "retryAfterSeconds": 60
  }
}
```

A `429` also carries `Retry-After`, `RateLimit-Limit`, `RateLimit-Remaining`, and
`RateLimit-Reset`, projected from the same `data` block so the two cannot disagree. They are
CORS-exposed, so a browser client can actually read them. Prefer the body if you need `scope` —
no standard header says *whose* budget ran out.

> ⚠️ The counters are in-process: they reset on restart and are not shared across replicas.
> Correct for a single-process sandbox, and recorded as the thing to swap for anything larger.

## Reading collections

Cursor pagination, forward-only. There is no total count and no `hasPrevious` — both cost a second
query that most callers never use. The console keeps its own stack of previous cursors to offer a
Back button.

## Typed client

Consuming from TypeScript, the router type flows straight through with no build step and no code
generation:

```ts
import type { AppRouterClient } from "@fintech-ledger-sandbox/api";
```

Change a procedure's shape and every call site stops compiling. That is the point of the RPC
surface; the OpenAPI surface exists for everyone who is not in this repository.

*Decision records: [ADR 0006](Decision-records) (write endpoint contract),
[ADR 0007](Decision-records) (rate limiting), [ADR 0010](Decision-records) (cross-currency
exchange).*

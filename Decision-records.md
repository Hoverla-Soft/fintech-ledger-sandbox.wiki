# Decision records

Load-bearing decisions, written down so the *why* survives the code.

Each ADR is **immutable once accepted**. A later decision that reverses one gets a new ADR that
supersedes it — history is never edited, which is the same rule the ledger itself follows. Format is
Context / Decision / Consequences / Status, kept to about a screenful.

All ten live in
[`docs/adr/`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/tree/main/docs/adr).

---

| # | Decision | |
|---|---|---|
| **0001** | [Internal packages export TypeScript source, not `dist`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0001-internal-package-src-exports.md) | The Turborepo internal-packages pattern, transpiled by each consuming bundler. Public entry points and one-way dependency direction are still enforced |
| **0002** | [Money is integer minor units as `bigint`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0002-money-representation.md) | With a known-exponent currency allowlist, so an unrecognised code is rejected rather than silently assumed to have two decimals |
| **0003** | [Balance and concurrency](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0003-balance-and-concurrency.md) | Materialized balances, ordered `SELECT … FOR UPDATE`, trigger-enforced immutability, and reconciliation as a continuously asserted invariant rather than a nightly job |
| **0004** | [Idempotency](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0004-idempotency.md) | Client-supplied keys enforced by database uniqueness via a **blocking plain `INSERT`** — explicitly not `ON CONFLICT DO NOTHING`, which double-posts |
| **0005** | [Tenant isolation](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0005-tenant-isolation.md) | The organization is derived from a verified membership row, never accepted as input; category-based `403`/`404` so nothing is enumerable. **Amended** to add database-level row-level security |
| **0006** | [Write endpoint contract](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0006-write-endpoint-contract.md) | Raw N-leg postings over a transfer shape, body-carried idempotency key, request hash over sorted canonical legs, every pre-persistence rejection audited |
| **0007** | [Rate limiting](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0007-rate-limiting.md) | Applied to the admin rung — the write set by construction — keyed by verified organization with a secondary per-user limit |
| **0008** | [Sandbox seed and reset](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0008-sandbox-reset.md) | Reset is a balance-compensating entry, never a deletion and never a per-transaction reversal. Bounded and resumable |
| **0009** | [Console session and tenancy model](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0009-console-session-and-tenant-model.md) | The active organization is session state changed only through the auth library; the query cache is cleared on organization switch and sign-out |
| **0010** | [Cross-currency exchange](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/adr/0010-cross-currency-exchange.md) | **Two linked single-currency transactions** committed together, not one multi-currency transaction — so every existing invariant survives untouched |

All ten are **Accepted**.

---

## Three worth reading in full

**0004, on idempotency**, because the rejected alternatives are more instructive than the choice. A
read-then-write pre-check races under `READ COMMITTED`. `ON CONFLICT DO NOTHING` returns no rows to
the loser without blocking, which is indistinguishable at the call site from a successful insert of
nothing — so the loser proceeds as though the key were fresh, and double-posts more confidently
than the naive version. The plain blocking `INSERT` is the boring option and the only correct one.

**0010, on cross-currency exchange**, because the tempting design is one transaction with legs in
two currencies, and that quietly breaks invariant 7 and everything built on it. Modelling an
exchange as two linked single-currency transactions keeps every invariant intact and puts the FX
position openly on a pair of bridge accounts, where it can be looked at, rather than hiding it
inside a transaction that no longer balances in any single currency.

**0008, on reset**, because "reset the demo data" sounds like `DELETE`, and cannot be. Invariant 8
has no convenience exception. Reset posts a compensating entry that drives every balance to zero;
the accounts stay, and the transaction count goes up.

## What is not recorded here

Nothing outstanding. The anticipated ADR on how the transfer screen composes an N-leg transaction
was never needed — those choices have not had to be revisited. The likeliest next candidate is FX
gain/loss recognition, if anyone ever asks the bridge accounts' accumulated positions to mean
something in a profit-and-loss statement.

Unresolved questions and assumptions that are *not* decisions live separately, in
[`docs/open-questions.md`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/open-questions.md).
Keeping the two apart matters: an ADR says what was decided and why, and a decision that has not
actually been made does not belong in that file.

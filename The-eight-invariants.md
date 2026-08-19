# The eight invariants

These are the correctness spec. Not goals, not guidelines — each one is enforced at a specific
place in the system and covered by a test that fails if it stops holding.

The list lives in
[`docs/product/requirements/ledger.md`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/product/requirements/ledger.md)
and every phase of work links back to it.

---

## 1 · Money is conserved

**Every transaction's postings net to zero.**

A transaction is at least two postings. The sum of debits equals the sum of credits, exactly, in
integer minor units. There is no code path that writes a single unpaired posting.

This is checked at *construction*, in `packages/core`, before persistence is even considered — an
unbalanced transaction cannot be built, so it cannot be saved. The console independently re-checks
it in the browser and shows you the result as the **Nets to zero** badge.

**Why integers.** Money is a `bigint` count of the currency's minor unit — cents, not dollars. Not
a float, not a decimal string that gets parsed during arithmetic. The currency's exponent comes
from an explicit allowlist, so an unrecognised code is rejected rather than silently defaulted to
two decimal places. JPY has no minor unit; BHD has three. Guessing is how you lose a factor of a
thousand. *([ADR 0002](Decision-records))*

## 2 · Balances reconcile

**For every account, at every moment: the stored balance equals the signed sum of its postings.**

Balances are materialized on the account row — recomputing from history on every read would not
survive a real ledger's size. So the materialized value and the history are updated inside the same
database transaction, and the equality is treated as a **continuously checkable invariant** rather
than something a nightly job repairs.

You can run the check yourself, across every account in the organization, from the Reconciliation screen. It reads the whole account set, not one page.

⚠️ Worth being precise about what this is: reconciliation is **assert-on-demand, not a background alarm**. Deliberate — a console polling it continuously would imply the ledger needs supervision — and the ambient seal caches its answer for 30 seconds. The practical consequence is that drift surfaces when someone asks, not the instant it happens. *([ADR 0003](Decision-records))*

## 3 · Atomicity

**A transaction posts completely, or not at all.**

Inside one database transaction: lock the involved accounts, check funds, insert the postings,
update the balances, back-fill the idempotency key, write the audit entry. Commit, or roll all of
it back.

There is exactly one place this needs a second transaction, and it is the interesting one. When an
attempt is **rejected**, everything written inside the failing transaction rolls back — including
any audit row placed there. So the rejection record is written afterward, in its own transaction.
"The write is atomic" and "the failure is still recorded" genuinely require two transactions, and
pretending otherwise loses the record. *([ADR 0003](Decision-records))*

## 4 · Idempotency

**One idempotency key produces exactly one transaction, even under concurrent retries.**

The key is reserved by inserting a row against a `UNIQUE (org_id, key)` constraint. The database
decides — there is no read-then-write pre-check, because two callers can both pass a pre-check
under `READ COMMITTED` and both proceed.

The insert is deliberately **not** `ON CONFLICT DO NOTHING`, which would let the loser continue as
though the key were fresh. A plain blocking `INSERT` makes the loser wait for the winner's outcome,
which is the behaviour you actually want from a retry.

Replay and conflict are then distinguished by a hash of the *validated domain payload*, with legs
sorted into a canonical order. A retry that reorders its legs, or spells `10.0` where the first
attempt said `10.00`, replays correctly instead of falsely conflicting.

Proven against real Postgres: N concurrent callers on one key produce one transaction.
*([ADR 0004](Decision-records) · [Idempotency and retries](Idempotency-and-retries))*

## 5 · No cross-tenant leakage

**No read or write ever crosses an organization boundary.**

Four independent layers, so no single forgotten `WHERE` clause can breach it:

1. The acting organization is **derived** from a verified `member` row on every request. It is
   never accepted as input — and a test walks the live router's schemas and fails if any procedure
   ever grows an organization field.
2. Every repository filters on that verified id.
3. Postgres composite `(id, org_id)` foreign keys reject a structurally cross-organization posting
   outright.
4. Row-level security: org-scoped work runs as an unprivileged role with the organization pinned on
   the connection, so a query that *forgets* its predicate returns nothing rather than everything.

Plus one property that is easy to skip: a cross-tenant id returns the **byte-identical** 404 a
missing id returns, so neither accounts nor organizations are enumerable.
*([ADR 0005](Decision-records) · [Multi-tenancy](Multi-tenancy))*

## 6 · Sufficient funds

**A `normal` account may never go negative.**

Checked *inside* the row lock, not before it — otherwise two concurrent transfers could both read
a sufficient balance and both proceed.

Locks are acquired in one statement over a **deduplicated and sorted** list of account ids, so
concurrent transfers always take them in the same relative order. Deadlock is not retried away
here; it is made structurally impossible.

The funds rule itself has exactly one implementation. The posting routine calls the domain function
rather than restating the rule as a SQL `WHERE balance + delta >= 0`. Persistence trusts the
domain; it never paraphrases it.

`external` accounts — funding and liability accounts representing money entering or leaving the
sandbox — may go negative. That is what makes them the counterparty for money arriving from
outside. *([ADR 0003](Decision-records))*

## 7 · One currency per transaction

**All postings in a transaction share one currency.**

Rejected at construction if they do not. Cross-currency movement is therefore not a
multi-currency transaction — it is an explicit **exchange**: two linked single-currency
transactions committed together, with the position sitting openly on a pair of auto-opened bridge
accounts.

The caller states the rate and the converted amount; the server verifies the conversion and refuses
a mismatch. Every existing invariant survives untouched, because neither half is ever a mixed-
currency entry. *([ADR 0010](Decision-records))*

## 8 · History is append-only

**Postings are never mutated or deleted. Corrections are reversing transactions.**

Enforced by database triggers, not by discipline. `UPDATE`, `DELETE`, **and** `TRUNCATE` on the
postings table are all rejected — the statement-level `TRUNCATE` trigger exists separately because
`TRUNCATE` never fires row-level triggers, a real gap caught in review rather than in production.

A reversal is a new transaction with mirrored legs, rebuilt from the **persisted rows** rather than
from anything in the request body. The original stays visible, marked reversed, linked to its
correction.

Reversing the same transaction twice is blocked by a partial unique index — again, not by a
read-then-write check, so two concurrent reversers cannot both succeed.
*([ADR 0003](Decision-records), [ADR 0006](Decision-records))*

---

## Two consequences people find surprising

**"Reset" does not delete anything.** Resetting the sandbox posts a balanced *compensating*
transaction that drives every balance to zero. The accounts stay, active and ready to be seeded
again, and the transaction count goes **up**. Invariant 8 does not have an exception for
convenience — a ledger that can erase its own past is not a ledger.
*([ADR 0008](Decision-records))*

**A refused transfer still leaves a trail.** The attempt itself vanishes completely — no
transaction, no postings, no stuck idempotency key. But the refusal is recorded, with its reason,
in the audit log. See invariant 3 for why that takes two database transactions.

## What proves all this

**783 tests across five packages** — domain, database, API, server, and console. The database and
API suites are not mocked: they start a real PostgreSQL 18 through Testcontainers and drive it,
including the concurrency races the design claims to survive and the forbidden SQL statements it
claims to reject.

The full map of what is covered, file by file — and what is not — is in
[`docs/test-coverage.md`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/test-coverage.md).

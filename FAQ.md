# FAQ

### Is this real money?

No. It is a sandbox, and it says so permanently in the sidebar of every screen. There is no payment
rail, no KYC, no PCI scope, and no way to move actual funds. The money is fake precisely so the
correctness can be real — you can seed, break, and reset it without consequence.

### Can I use this in production?

Not as-is, and the [Security](Security) page lists exactly why: the rate limiter counts
in-process so it cannot span replicas, a privileged database role can still disarm the
immutability triggers, the persisted `request_hash` has no version tag, and CI is currently
blocked from running. None of that is hidden.

What you *can* use is the model. The double-entry core, the idempotency mechanism, the tenant
isolation layering, and the write path are the parts worth copying, and each has a
[decision record](Decision-records) explaining the alternatives that were rejected and why.

### Why double-entry instead of a `balance` column?

You will end up with double-entry eventually; the question is whether you get there before or after
your first reconciliation incident.

A `balance` column alone cannot answer "why is this number what it is". Postings can. And because
the balance is derived from an append-only history, it is always *checkable* — which is what turns
"we think the balances are right" into something you can press a button and prove.

The materialized balance still exists here, for read performance. It is just no longer the source of
truth; see [Data model](Data-model).

### Why is money a `bigint` and not a decimal?

Because a currency's minor unit is an integer, and integers do not drift.

Amounts are counts of the smallest unit — cents for USD, whole yen for JPY, thousandths for BHD —
and the exponent comes from an explicit allowlist rather than a default. An unrecognised currency
code is rejected rather than silently assumed to have two decimal places, because guessing is how
you lose a factor of a thousand. *([ADR 0002](Decision-records))*

### Why does the API take an array of postings instead of `{ from, to, amount }`?

Because a transfer shape would make the interesting rejections unreachable. If the API only accepts
two legs by construction, `too_few_postings` and `unbalanced_transaction` can never fire — and a
three-leg fee split becomes a special case rather than the ordinary thing it is.

The postings array maps one-to-one onto the domain model, so what the API accepts is exactly what
the ledger can represent. *([ADR 0006](Decision-records) · [API guide](API-guide))*

### Why can't I just delete a transaction?

You cannot, and neither can anyone with direct database access. Triggers reject `UPDATE`, `DELETE`,
and `TRUNCATE` on postings.

Corrections are reversals: a new transaction with mirrored legs, linked to the original, which stays
visible and marked reversed. That is not a UI convention — it is what the database allows.

### Then what does "Reset sandbox" do?

It posts a balanced **compensating** transaction that drives every balance to zero. The accounts
stay, active and ready to be re-seeded, and the transaction count goes **up**.

Watch the History page while you do it. Invariant 8 has no exception for convenience.
*([ADR 0008](Decision-records))*

### What happens if I retry a request?

Nothing bad, provided you reuse the idempotency key. Same key and same payload replays the original
result; same key and a *different* payload is a `409`.

The mechanism is a `UNIQUE` constraint and a blocking `INSERT`, not a read-then-write check — and
the difference between those two matters enormously. [Idempotency and retries](Idempotency-and-retries)
explains why the obvious implementations both double-post.

### Why do I get a 404 instead of a 403 for another organization's data?

So you cannot tell the difference. If "forbidden" and "missing" returned different responses, you
could enumerate another tenant's ids without ever reading a row — and discover which organizations
exist by probing.

The responses are byte-identical, and error messages are fixed strings that never echo back the id
you sent. *([Multi-tenancy](Multi-tenancy))*

### Why is the authenticated API "only" 3 000 req/s when the health check does 21 000?

That gap is the price of verifying tenancy honestly. Every single request resolves the session and
re-verifies membership against the database, with no caching, so that revoking someone's access
takes effect on the very next request instead of whenever a cache expires.

Caching it would buy throughput and introduce a window in which a removed member still has access.
For a ledger, that is the wrong trade. [Performance](Performance) has the full numbers.

### Why isn't there a total count on the transaction list?

Cursor pagination is forward-only here. A total costs a second query that most callers never look
at, and on a growing table it is the query that gets slow first.

The console keeps its own stack of previous cursors so it can still offer a Back button.

### What is maker-checker and why would I turn it on?

It is the four-eyes rule: with it enabled, **every** direct balance change is refused and must go
through the approvals queue instead — create, reverse, exchange, and even seeding and resetting the
sandbox.

They all sit on a shared ladder rung rather than each calling a guard, because the first version was
a per-handler helper and three handlers did not call it. Turning the control off is itself audited.

### Do I need Docker?

To run the app, yes — PostgreSQL runs in a container. To run the *full* test suite, also yes: the
database and API suites start their own PostgreSQL through Testcontainers.

The domain, console, and server suites need neither. See [Running it locally](Running-it-locally).

### Why is the OpenAPI base path `/api-reference`?

Because the reference UI and the JSON API are the same router mounted at the same prefix — the docs
are generated from the schemas that validate real requests, so they cannot drift from the API they
describe. The spec is at
[`/api-reference/spec.json`](https://api-fintech-ledger-sandbox.up.railway.app/api-reference/spec.json).

### Can I contribute?

Yes — read
[CONTRIBUTING.md](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/CONTRIBUTING.md)
first. The short version: open an issue, write a scoped task file, stay inside the scope, and never
make a check pass by weakening it. The [Engineering standard](Engineering-standard) explains why
the process is shaped that way.

### I found a security issue.

Do not open a public issue. Use
[GitHub's private reporting](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/security/advisories/new);
the scope and expectations are in
[SECURITY.md](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/SECURITY.md).

Probing the ledger's logic on the live demo is fine and expected. Volumetric load and automated
scanners are not — run those locally.

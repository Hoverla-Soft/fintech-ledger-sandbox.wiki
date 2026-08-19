# Idempotency and retries

**Invariant 4: one idempotency key produces exactly one transaction, even under concurrent
retries.**

A network timeout tells the caller nothing about whether the write happened. Retrying is the only
sane response, so the server has to make retrying safe. Here is exactly how.

---

## The contract

Every write carries a caller-supplied `idempotencyKey`.

| Situation | Result |
|---|---|
| Fresh key | Posts. Response has `replayed: false` |
| Same key, **same** payload | Returns the original transaction unchanged. `replayed: true`. Nothing is posted |
| Same key, **different** payload | `409 Conflict`, reason `idempotency_conflict`. Nothing is posted |
| Key from a previous **rejected** attempt | Free to reuse — the failed attempt rolled its reservation back |

The key is scoped per organization: `UNIQUE (org_id, key)`. Two organizations can use the same key
string without interfering.

## Why a plain `INSERT`, not `ON CONFLICT DO NOTHING`

This is the single most load-bearing line in the whole mechanism.

The obvious implementations both break:

**A read-then-write pre-check** ("does this key exist? no? then post") is a race. Under
`READ COMMITTED`, two concurrent callers both read *no key*, both pass the check, and both post. You
have now double-charged someone.

**`INSERT … ON CONFLICT DO NOTHING`** looks like it fixes that, and does not. It returns *no rows*
to the loser without blocking — which is indistinguishable, at the call site, from having inserted
nothing because there was nothing to insert. The loser proceeds as though the key were fresh. Same
double-post, arrived at more confidently.

So the reservation is a **plain, blocking `INSERT`**. The winner holds the row lock until it
commits or rolls back. The loser *waits* — and then finds out what actually happened:

```mermaid
sequenceDiagram
    participant A as Caller A
    participant B as Caller B (retry)
    participant PG as Postgres

    A->>PG: INSERT key — succeeds, lock held
    B->>PG: INSERT same key — BLOCKS
    A->>PG: post transaction, back-fill key
    A->>PG: COMMIT
    PG-->>B: unique violation
    B->>PG: read the committed key row
    alt request hash matches
        PG-->>B: replay A's transaction
    else request hash differs
        PG-->>B: 409 idempotency_conflict
    end
```

Blocking is the feature. A retry that waits 4 milliseconds for the truth is strictly better than a
retry that guesses instantly.

## Replay versus conflict: what gets hashed

Distinguishing "this is the same request again" from "this key is being reused for something else"
requires comparing payloads. *Which* payload matters.

The hash is taken over the **validated domain payload**, not the raw request body, with the legs
sorted into a canonical order.

That means a retry still replays correctly when it:

- lists the same legs in a different order,
- spells an amount `10.0` where the first attempt said `10.00`,
- differs in JSON key order or whitespace.

All of those are the same economic event. Hashing the raw bytes would have called them conflicts
and refused a legitimate retry — which pushes the caller toward generating a fresh key, and a fresh
key is how you double-post.

## The reserved namespace

The approvals queue posts under a server-derived key of the form `approve:<pendingId>`, and every
admin can see those pending ids.

So a caller-supplied key starting with `approve:` is **refused**. Without that rule, an admin could
pre-burn the key for a pending transfer with a different payload — creating a permanent
`idempotency_conflict` that blocks that transfer from ever being approved. A denial-of-service made
of one string.

One shared schema enforces the rule, so all six key-taking procedures inherit it rather than five
of them remembering to.

Relatedly: `approvals.approve` takes **no** key from the caller at all. The server derives it from
the pending row's id, so the `UNIQUE` constraint makes one pending transfer yield at most one
transaction — and a double-click *replays* instead of posting twice.

## What proves it

- **Real-concurrency test against real Postgres**: N simultaneous callers on one key produce exactly
  one transaction.
- **Sequential double-approve and two admins approving concurrently**: both assert exactly one
  transaction and one balance movement.
- **The pre-burn attack**: the reserved-namespace key is rejected, and the approval it targeted
  still succeeds.

## Visible in the latency profile

From the [benchmark harness](Performance):

| Operation | p50 | max |
|---|---|---|
| Fresh transfer post | 4.91 ms | 17.95 ms |
| Idempotent replay | 2.87 ms | 4.94 ms |

The replay path is consistently faster and much more tightly bounded, because a replay is a lookup,
not a posting. The harness asserts `replayed: false` on every fresh post and `replayed: true` on
every replay, so the numbers provably measure the path they claim to.

## Honest gaps

- **The key rides in the body, so infrastructure cannot see it.** Proxies and retry middleware
  that understand the conventional `Idempotency-Key` *header* see nothing here. A header alias
  would be purely additive and does not exist yet.
- **`request_hash` is a persisted format with no version tag.** Change the canonicalization and
  every stored hash mismatches at once, turning honest retries into `409`s with no marker to
  diagnose why. Cheap to fix now, expensive later.
- **`actorId` is excluded from the hash.** Admin B retrying admin A's exact request under the
  same key is served A's result. Deliberate and bounded — both are already write-authorized in
  that tenant — but real.
- **Contention is not free.** The losing caller blocks for the winner's entire posting
  transaction before learning replay-or-conflict. That is the latency-for-correctness trade, not
  a defect.

*Decision records: [ADR 0004](Decision-records) (idempotency) and [ADR 0006](Decision-records)
(write endpoint contract).*

# Multi-tenancy

**Invariant 5: no read or write ever crosses an organization boundary.**

Isolation is not one `WHERE` clause you have to remember. It is four layers, arranged so that
forgetting any one of them still fails safe.

```mermaid
flowchart TD
    A["1 · Session claim<br/>activeOrganizationId"]
    B["2 · Middleware<br/>verified against a member row,<br/>every request, never cached"]
    C["3 · Repositories<br/>every query filters on the verified id"]
    D["4 · Postgres<br/>composite FKs + row-level security"]

    A -- "a claim, not a fact" --> B
    B -- "verified orgId in context" --> C
    C --> D
```

---

## Layer 1 → 2 · The organization is derived, never accepted

**No procedure anywhere takes an organization id as input.** The acting organization comes out of
the session and is then *verified* against a real membership row before any handler runs.

This is machine-checked. A test walks the live router, introspects the real validation schemas, and
fails if a forbidden field ever appears. A future endpoint cannot quietly reintroduce the hole —
someone has to make a test go red to do it.

Verification happens on **every request**, with no caching. That is a deliberate cost: revocation
takes effect on the very next request, with no window in which a removed member still has elevated
access. A session naming an organization the user has left fails with `403`.

## Layer 3 · Repositories filter on the verified id

Every read and write carries the verified organization id into its query predicate. Tested
positively *and* negatively, per repository: a cross-organization id must behave exactly like an
id that does not exist.

## Layer 4 · Postgres enforces it too

Two mechanisms, because they cover different failures.

**Composite foreign keys.** A posting's references are `(account_id, org_id)` and
`(transaction_id, org_id)`, not just `account_id` and `transaction_id`. So Postgres itself rejects a
posting whose organization disagrees with the organization owning its account — even if application
code forgets the predicate entirely. This blocks structurally cross-organization **writes**.

**Row-level security.** Composite keys do not stop a *read* that forgets its predicate. So
org-scoped work runs inside a scope that pins the organization on the connection and drops into an
unprivileged role for the duration of the transaction.

The mechanism is worth understanding, because two details make or break it:

- A table's **owner is exempt** from row-level security unless the table is marked `FORCE`. The
  application connects as the owner. Marking the tables `FORCE` would also subject migrations, the
  Testcontainers harness, and every direct-insert test fixture. Instead a separate unprivileged
  role exists, the owner keeps its bypass, and the application *drops into* the restricted role for
  the duration of each org-scoped request.
- The policy compares `org_id` against a per-transaction setting. When that setting was never
  assigned it reads as `NULL`, and `org_id = NULL` is `NULL` — which is not `TRUE`. So a query
  issued without a scope matches **no rows at all**, rather than matching everything.

That last property is the whole point: **forgetting to scope yields nothing, not everyone's data.**

The role switch is applied with `SET LOCAL ROLE`, which reverts at commit — so a pooled connection
is never left in a switched state.

## No existence oracle

A subtle one that is easy to get wrong.

| Situation | Response |
|---|---|
| Account id does not exist | `404`, reason `account_not_found` |
| Account id exists, belongs to another organization | `404`, reason `account_not_found` — **byte-identical** |
| Session names an organization that does not exist | `403`, reason `not_a_member` |
| Session names a real organization the user is not in | `403`, reason `not_a_member` — **identical** |

If "forbidden" and "missing" were distinguishable, you could enumerate another tenant's ids — or
discover which organizations exist — without ever reading a row. Error messages are fixed strings,
never interpolated with the offending id, for the same reason.

## The console does not hold a copy

The active organization lives only in the session. Switching organizations **clears the entire
client query cache**.

That is not paranoia about the server. No query key carries an organization id — deliberately, so
that no client-side code can accidentally scope something the server is responsible for scoping. A
stale cache would therefore *look* exactly like a tenant leak in a system whose isolation is
perfectly intact, and nobody should have to debug that.

## What proves it

| | |
|---|---|
| Router introspection test | Fails if any input schema grows an organization field |
| API-boundary matrix | Two organizations, every read and write procedure, cross-access must 404/403 |
| Repository matrix | Every read repository plus the posting routine, positive and cross-org cases |
| Row-level security suite | Includes a cross-organization **write** rejected by the database itself |
| Composite FK constraints | Postgres rejects a structurally cross-org posting |

## Known boundary

**Anyone with direct database credentials bypasses the API middleware entirely.** What survives at
that level is the composite foreign keys, the immutability triggers, and row-level security for any
caller that connects as the unprivileged role.

This is a recorded boundary rather than an oversight — it is written into the decision record and
the [Security](Security) page's threat model, and it is the honest limit of what application-layer
isolation can promise.

*Decision records: [ADR 0005](Decision-records) (tenant isolation, plus its row-level security
amendment) and [ADR 0009](Decision-records) (console session and tenancy model).*

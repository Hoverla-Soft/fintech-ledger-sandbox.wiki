# Architecture

How the system is put together, and where each guarantee is actually enforced.

The deeper, code-linked version lives in
[`docs/showcase/architecture.md`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/showcase/architecture.md);
this page is the map you read first.

---

## 1 · System context

```mermaid
flowchart LR
    subgraph Browser
        WEB["apps/web<br/>React 19 + TanStack Router"]
    end

    subgraph "apps/server — one Hono process"
        AUTHH["/api/auth/*<br/>Better Auth handler"]
        RPC["/rpc<br/>typed oRPC"]
        OAPI["/api-reference<br/>OpenAPI + reference UI"]
    end

    DB[("PostgreSQL 18<br/>Drizzle ORM")]

    WEB -- "session cookie" --> AUTHH
    WEB -- "typed calls over fetch" --> RPC
    RPC --> DB
    OAPI --> DB
    AUTHH --> DB
```

One HTTP process serves three surfaces. The important one is the third: `/api-reference` re-exposes
**the same router** as an OpenAPI document. The human-readable API docs are generated from the
schemas that actually validate requests, so they cannot drift from the API they describe.

The console talks to the API through a client typed end to end against the router — no hand-written
client, no code-generation step. Change a procedure's shape and the console stops compiling.

On every request, a small context layer resolves the session cookie into a minimal
`{ userId, activeOrganizationId }`. That is an anti-corruption boundary on purpose: routers never
depend on the auth library's plugin-shaped session type, and tests can build a context from a plain
object.

## 2 · Package graph

pnpm workspaces and Turborepo. The graph is drawn from the actual dependencies in each workspace
manifest, not from an aspiration.

```mermaid
flowchart TD
    WEB["apps/web"]
    SERVER["apps/server"]
    API["packages/api"]
    AUTH["packages/auth"]
    CORE["packages/core<br/>zero runtime deps"]
    DBP["packages/db"]
    ENV["packages/env"]
    UI["packages/ui"]

    WEB --> API
    WEB --> CORE
    WEB --> UI
    WEB --> ENV
    SERVER --> API
    SERVER --> AUTH
    SERVER --> DBP
    SERVER --> ENV
    API --> AUTH
    API --> CORE
    API --> DBP
    API --> ENV
    AUTH --> DBP
    AUTH --> ENV
    DBP --> CORE
    DBP --> ENV
```

One-way and acyclic. Two edges are worth pointing at:

**`packages/core` depends on nothing.** Not on a sibling package, not on any runtime dependency at
all — its dependency list is empty. Money as `bigint` minor units, the balanced-transaction rule,
the funds rule, account behaviour: all of it is unit-tested with no database, no HTTP, and no
validation library. Even Zod is kept out at the contract boundary. This purity is the property the
whole reference implementation exists to demonstrate.

**`packages/db → packages/core` is deliberate.** The posting routine calls the domain's funds rule
and transaction model *at runtime* rather than restating them in SQL. Every invariant has exactly
one implementation, ever — never a code version and a SQL version that drift apart.

## 3 · The transfer write path

What actually happens when a transfer is posted:

```mermaid
sequenceDiagram
    participant C as Client
    participant P as procedure ladder
    participant H as handler + domain
    participant D as posting routine
    participant PG as Postgres

    C->>P: create transfer (cookie + idempotency key)
    P->>PG: verify membership for the session's org
    Note over P: 401 no session · 403 not a member /<br/>wrong role / approval required · 429 rate limited
    P->>H: verified { orgId, actorId, role }
    H->>H: schema validation, then build a balanced Transaction
    Note over H: unbalanced · currency mismatch · too few legs<br/>rejected here — audited, then 422
    H->>H: hash the canonical domain payload
    H->>D: post it
    D->>PG: BEGIN
    D->>PG: INSERT idempotency key — UNIQUE (org_id, key)
    alt key held, same request hash
        D-->>H: replay the original — nothing posted
    else key held, different hash
        D-->>H: 409 conflict (audited)
    else fresh key
        D->>PG: SELECT … FOR UPDATE — ids deduped and sorted
        D->>D: apply the funds rule per account
        D->>PG: INSERT postings · UPDATE balances
        D->>PG: back-fill key · write audit entry
        D->>PG: COMMIT — all of it, or none
    end
    H-->>C: transaction, postings, resulting balances, replayed flag
```

Four design decisions are visible in that shape:

**Authorization is the ladder, not handler code.** Procedures are built on rungs —
public → authenticated → organization-scoped → admin → direct-post. *Which rung a procedure is
built on is its access-control decision.* There is no permission check buried in a handler for
someone to forget. The rate limiter sits after the role check, so a rejected viewer cannot burn the
organization's write quota.

**The database decides idempotency.** Covered in [Idempotency and retries](Idempotency-and-retries).

**Deadlock is impossible, not retried.** Account ids are deduplicated and **sorted** before a single
`SELECT … FOR UPDATE`, so concurrent transfers always acquire locks in the same relative order.

**Rejections cost two transactions.** The failing one rolls back everything, including its own key
reservation; the audit row is then written separately so the record survives.

This path is tested against real Postgres via Testcontainers, including the concurrency and
atomicity races it claims to survive.

## 4 · Tenant isolation

Four layers, so no single mistake breaches it. Detailed in [Multi-tenancy](Multi-tenancy).

```mermaid
flowchart TD
    A["Session claim<br/>activeOrganizationId"]
    B["Middleware<br/>verifies the claim against a member row<br/>every request, never cached"]
    C["Repositories<br/>every query filters on the verified id"]
    D["Postgres<br/>composite FKs + row-level security"]
    T1["Test: no input schema may carry an org field"]
    T2["Test: cross-org id ≡ missing id, per repository"]

    A -- "a claim, not a fact" --> B
    B -- "verified orgId" --> C
    C --> D
    T1 -.enforces.-> B
    T2 -.enforces.-> C
```

## The stack

TypeScript end to end, strict, in a pnpm + Turborepo monorepo.

| Layer | Choice |
|---|---|
| Frontend | React 19 · Vite · TanStack Router · TanStack Query · Tailwind CSS v4 · Base UI |
| API | Hono · oRPC (typed RPC + generated OpenAPI) · Zod |
| Auth | Better Auth with its organization plugin |
| Data | PostgreSQL 18 · Drizzle ORM + drizzle-kit |
| Testing | Vitest 4 · Testcontainers · Playwright · Testing Library |
| Tooling | Biome (lint + format) · Turborepo · GitHub Actions |
| Observability | pino, structured, with logger-level redaction |

Full rationale for every row, including the ones deliberately set to *none*, is in
[`docs/development/tech-stack.md`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/docs/development/tech-stack.md).

### One structural note

Workspace packages export TypeScript **source** through their public `exports` map, transpiled by
each consuming app's bundler, rather than a built `dist/`. This is the modern Turborepo internal-
packages pattern and a documented divergence from the generic build contract
*([ADR 0001](Decision-records))*.

What is not relaxed: consumers import only through a package's public entry point, never by
reaching into internal file paths, and the dependency direction stays one-way.

# Ledger sandbox

**A payments-style, double-entry, multi-tenant ledger. Fake money, real correctness.**

[Open the live demo](https://fintech-ledger-sandbox.up.railway.app) ·
[API reference](https://api-fintech-ledger-sandbox.up.railway.app/api-reference) ·
[Source](https://github.com/Hoverla-Soft/fintech-ledger-sandbox)

![Seeding a demo organization, a three-leg marketplace fee split whose journal nets to zero, and all six accounts reconciling](https://raw.githubusercontent.com/wiki/Hoverla-Soft/fintech-ledger-sandbox/media/ledger-demo.gif)

---

## What this is

Most financial software gets money movement wrong in the same handful of ways. A retry posts
twice. A stored balance drifts away from the transaction history it is supposed to summarise. A
correction silently edits the past. One customer's data shows up in another customer's report.

None of these are exotic. They are what you get by default when a ledger is built as a CRUD app
with a `balance` column.

This is a working ledger built so that those failures are **structurally impossible** rather than
carefully avoided — and it shows you the proof for each one, in an application you can click
through in five minutes.

It is a reference implementation, not a product. The money is fake precisely so the correctness
can be real: seed it, break it, reset it, nothing is at stake.

## Where to start

| If you want to… | Go to |
|---|---|
| See it work, right now | [Live demo walkthrough](Live-demo-walkthrough) |
| Understand what it promises and why you should believe it | [The eight invariants](The-eight-invariants) |
| See how it is built | [Architecture](Architecture) |
| Call it from your own code | [API guide](API-guide) |
| Run it on your machine | [Running it locally](Running-it-locally) |
| Judge the engineering | [Security](Security) · [Performance](Performance) · [Decision records](Decision-records) |
| Understand how the work itself was done | [Engineering standard](Engineering-standard) |
| Ask the obvious question | [FAQ](FAQ) |

## The short version

A **transaction** is an atomic, balanced set of at least two **postings**. Each posting is one leg
— a debit or a credit — against one **account**, for a positive integer amount of minor units.
Debits equal credits, always, in a single currency. That is the whole model, and every feature in
the console is a consequence of it.

```mermaid
flowchart LR
    T["Transaction<br/>marketplace payout"]
    P1["Posting: debit<br/>Marketplace Seller · 950.00"]
    P2["Posting: debit<br/>Platform Fees · 50.00"]
    P3["Posting: credit<br/>Operating · 1 000.00"]
    T --> P1
    T --> P2
    T --> P3
    P1 -.->|"Σ debits = Σ credits"| P3
    P2 -.-> P3
```

A seller is paid, a platform takes its cut, and the funding account is drawn down by exactly the
sum of the two. Nothing was created; 1 000.00 moved and split. The console re-sums those legs as
integers in the browser and shows you a **Nets to zero** badge — not as decoration, but because a
claim you cannot check is not worth making.

From there:

- The **stored balance** on each account always equals the signed sum of its own postings. You can
  re-verify that for every account in the organization, on demand, from the Reconciliation screen.
- **Postings are never mutated or deleted.** Database triggers reject `UPDATE`, `DELETE`, and
  `TRUNCATE` outright. A correction is a new transaction with mirrored legs; the original stays
  visible, marked reversed.
- **Retrying a write is safe.** The caller supplies an idempotency key. The same key with the same
  payload replays the original result. The same key with a *different* payload is a conflict, never
  a second posting.
- **An organization is a hard boundary.** The acting organization is derived from a verified
  membership row and can never be supplied as input. Postgres enforces it too, through composite
  foreign keys and row-level security.

Each of those is expanded, with the enforcement point and the test that proves it, in
[The eight invariants](The-eight-invariants).

## What it is not

No real payment rail, no KYC, no regulatory surface, no PCI scope. No interest accrual, no holds
or authorizations, no bank-statement reconciliation. Those are out of scope by decision, not by
omission — the reasoning is recorded rather than assumed.

The documentation marks what is genuinely unfinished with ⚠️ rather than leaving it out. Start
with the [Security](Security) page if you want to see how that reads in practice.

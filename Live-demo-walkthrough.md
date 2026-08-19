# Live demo walkthrough

Five minutes, six stops. Every step below is real: the demo data is posted through the same write
path the API uses, so nothing here is staged for the tour.

**Open the console:** <https://fintech-ledger-sandbox.up.railway.app>

Sign up with any email — it is a sandbox, no verification, no real funds — and create an
organization when prompted. You land on the **Overview** with an empty ledger.

> The **Sandbox** badge in the bottom-left is permanent and deliberate: *fake money, no real funds
> move here.* If you ever see this application without that badge, something is wrong.

---

## 1 · Seed a working ledger

**Sandbox → Run scenarios.**

One click posts a small but realistic set of events:

| Scenario | What it does |
|---|---|
| `funding` | Money enters the sandbox from an external funding account |
| `payroll` | Two salary payments out of an operating account |
| `marketplace_payout` | A three-leg payout: a seller is paid and a platform fee is taken, in one atomic entry |
| `insufficient_funds` | A transfer a customer account cannot afford — **expected to be refused** |
| `reversal` | A posted transaction is undone, correctly |

Six rows appear, because the reversal produces two: the original and its mirror.

## 2 · Read the outcomes honestly

Look at the `insufficient_funds` row. It says **refused as expected**, and it has no transaction id
— just a dash.

That is the point of including it. A ledger that never refuses anything has not demonstrated that
it *can* refuse. The seed set deliberately contains a transfer that must fail, so you can see the
failure rather than take the success on faith.

Note what did and did not happen:

- **Nothing was posted.** No transaction, no postings, no balance movement. The whole attempt
  rolled back.
- **The refusal was still recorded.** Open **Audit** and you will find it. The rejection is written
  in its own separate database transaction, precisely because a record written inside the failing
  one would have rolled back along with it.

## 3 · Watch money split without being created

Click the `marketplace_payout` transaction id. Scroll to the **Journal**.

| Account | Debit | Credit |
|---|---|---|
| Marketplace Seller | 950.00 USD | — |
| Platform Fees | 50.00 USD | — |
| Operating | — | 1 000.00 USD |
| **Totals** | **1 000.00 USD** | **1 000.00 USD** |

Then the badge: **Journal integrity → Nets to zero**.

That badge is computed in your browser, from the rows you are looking at, by re-summing the legs as
integers — rescaled to a common fraction width first, so that `1.0` and `10` cannot be made to look
like they balance. It is a check, not a label.

A payout and its platform fee are **one** transaction here, not two transfers that happen to be
adjacent. There is no instant in which the seller has been paid and the fee has not.

## 4 · Verify the balances against their own history

**Reconciliation.**

Every account in the organization, with three columns that matter: the balance the system has
**recorded**, the balance **computed** by summing that account's postings from scratch, and the
**drift** between them.

The drift column is empty and the banner reads *All 6 accounts reconcile*.

Press **Re-check** and it runs again, right now, against live data. This is not a nightly batch job
whose output you are being shown — the guarantee is meant to hold at every moment, so the check is
available at every moment.

The **Verified · 6 accounts** seal in the sidebar is the same check, running ambiently.

## 5 · Undo something without editing the past

Open a posted transaction and press **Reverse**.

The original does not change. It gains a red **reversed** badge and stays exactly as it was. A
*new* transaction appears with the legs mirrored — debits become credits — linked back to what it
undoes.

This is not a stylistic preference. `UPDATE`, `DELETE`, and `TRUNCATE` on the postings table are
rejected by database triggers. Even with direct SQL access and full privileges, you cannot edit a
posted row. The only correction available to anyone is a new entry.

Try reversing the same transaction twice: the second attempt returns `already_reversed`, enforced
by a unique index rather than a read-then-write check, so two people pressing the button
simultaneously cannot both succeed.

## 6 · Try to leak data across organizations

This is the stop worth doing slowly, because what you are looking for is **nothing at all**.

1. Open any transaction and **copy its URL**.
2. Top bar → organization switcher → **Manage organizations** → create a second organization.
3. You land in it. The ledger is empty. Accounts, empty. History, empty.
4. Now paste that copied URL — a real, valid transaction id belonging to the first organization.

**Transaction not found. No transaction with that id exists in this organization.**

Byte-identical to what a genuinely nonexistent id returns. That is deliberate: if "forbidden" and
"missing" looked different, you could map another tenant's ids without ever reading a row.

Also worth noticing: the second organization's ledger is empty, not *filtered* empty. Switching
organizations clears the console's entire query cache. No query key carries an organization id —
that is the whole design — so a stale cache would *look* like a leak in a system whose isolation is
perfectly intact.

Switch back. Everything is still there.

---

## What to do next

| | |
|---|---|
| **Reset it** | **Sandbox → Reset balances.** Watch the transaction count go *up*. Reset unwinds the money with a balanced compensating entry; it does not delete history, because nothing can |
| **Turn on approvals** | With maker-checker enabled, every direct balance change is refused and routed through the **Approvals** queue — including seeding and resetting |
| **Break it via the API** | The [API guide](API-guide) covers the write contract, the idempotency key, and every error reason |
| **Read how it holds** | [The eight invariants](The-eight-invariants) |

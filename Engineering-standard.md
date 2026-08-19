# Engineering standard

The ledger is the demo. **The process is the product.**

This repository is the reference implementation of HoverlaSoft's AI-first engineering standard — a
way of working designed for teams where humans and AI agents both write code, and where the
expensive failure is not a bad line of code but an unrecorded decision or a silently widened scope.

Everything below is in the repository, running. The mechanisms themselves live in
[`.claude/`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/tree/main/.claude) and [`CLAUDE.md`](https://github.com/Hoverla-Soft/fintech-ledger-sandbox/blob/main/CLAUDE.md).

```mermaid
flowchart TD
    T["Task file declares<br/>Goal + Scope"] --> W["Session starts<br/>scope written to disk"]
    W --> E["Edit / Write"]
    E --> PRE{"Pre-edit hook<br/>checks the path"}
    PRE -- "outside declared Scope" --> B["Edit blocked"]
    PRE -- "in scope" --> POST["Post-edit hooks:<br/>migration integrity (blocking)<br/>+ area review guards"]
    POST --> V["Verification:<br/>lint · types · tests · build · migration guard"]
    V --> D["Docs synced:<br/>ADRs · test coverage · open questions"]
    D --> A["Task archived"]
```

---

## 1 · Every change starts as a scoped task file

No non-trivial change begins as an edit. It begins as a file that forces the questions which are
cheap before coding and expensive afterwards:

- **Goal** — the outcome, not the implementation steps
- **Scope** — every path the task may touch
- **Out of scope** — what *not* to fix while you are in there
- **Acceptance criteria** and a **Verification** block naming the exact commands that must pass
- A **spec completeness checklist**, with every item either checked or marked `N/A: <reason>` —
  never left blank

## 2 · Scope is enforced by tooling, not discipline

The Scope section is machine-read. A pre-edit hook runs before every file write and **blocks** edits
to paths outside it.

This is the load-bearing idea. "Please stay in scope" is advice, and advice loses to a plausible
adjacent refactor at 2 a.m. or to an agent that has decided it knows better. A hook that returns a
denial is not advice.

The consequence is that scope creep becomes a **visible event**: to widen scope you have to edit the
task file and say why, which leaves a record. One real example from this repo's history is a
mid-task expansion to extract shared error-code detection rather than duplicate it — documented,
with reasoning, in the task file itself.

## 3 · Review guards run automatically, by area

Editing a file triggers the review skills relevant to what it is — backend architecture, backend
reliability and security, frontend component structure, frontend data-fetching states, database
architecture, migration safety, integration contracts, infrastructure, spec completeness.

They are checklists that run *at the moment of the edit*, not a pass someone remembers to do later.
Migration and seed edits additionally trigger a **blocking** integrity check on the migration
journal, which also runs in CI.

## 4 · Decisions are recorded before they are forgotten

Load-bearing decisions become [ADRs](Decision-records) within days of being made — Context,
Decision, Consequences, Status — and are immutable once accepted.

Things that are genuinely *undecided* go in a separate open-questions file. Keeping those apart
matters more than it sounds: a decision that has not actually been made does not belong in a
decision record, and an assumption nobody has examined does not belong anywhere else.

## 5 · Documentation drift is treated as a defect

If a change makes a line in the docs wrong, fixing that line is part of the change. Several
documents in this repository carry explicit corrections — *"this row said the opposite until
2026-08-16 and contradicted the workflow file's own comment"* — rather than being quietly rewritten.

That is a deliberate choice about what documentation is for. A doc that silently updates is a doc
you cannot trust about its own past.

## 6 · Nothing undeclared gets installed

A single file is the source of truth for which frameworks and libraries this project uses. Every
skill and agent in the repository is written generically and reads that file rather than assuming a
stack.

If a change needs a library that is not declared there, the declaration is updated first, with its
reasoning, before anything is installed. The alternative — an agent helpfully adding a dependency
because it is the one it knows — is how a codebase ends up with three date libraries.

## 7 · A check is never made to pass by weakening it

The rule is stated plainly and it is the one most worth keeping: a failed check returns to the
responsible area and gets fixed there. Narrowing a lint rule, deleting an assertion, or relaxing a
type until the pipeline turns green destroys the only signal that had something to say.

There is a visible instance of the opposite in this repo: the lint script was tightened so that
*warnings* fail the build, after a configuration subtlety was found to be silently discarding config
and linting build output.

## The verification suite

```bash
pnpm audit --audit-level=high
pnpm lint
pnpm check-types
pnpm test
pnpm build
node .claude/scripts/migration-integrity-guard.js --check
```

**783 tests across five packages**, with the database and API suites running against real
PostgreSQL through Testcontainers rather than mocks.

> ⚠️ **CI is not currently running.** It has run — thirteen times, seven of which executed the
> full five-step suite and passed. Every run since **2026-08-16 21:03 UTC** dies at zero steps
> with *"the job was not started because your account is locked due to a billing issue"*, for
> every account including Dependabot, while both billing pages show nothing owed. A stuck flag,
> not a debt. The workflow itself is proven good.

## What this is for

The standard exists because AI-assisted development changes which failures are cheap and which are
expensive. Generating code is cheap now. What stays expensive:

- knowing what was decided, and why, six months later;
- keeping a change from quietly becoming three changes;
- keeping documentation true when the code moves faster than anyone reads;
- and keeping the definition of "done" from drifting toward "the checks are green".

Every mechanism on this page targets one of those. The ledger domain was chosen because it is
unforgiving — money that does not balance is obviously wrong, in a way that a CRUD app's rough edges
never are. A standard that survives a double-entry ledger with multi-tenancy will survive most
things.

# Roadmap: FreeAgent Faircopy

FreeAgent Faircopy is a read-only bridge from FreeAgent to queryable accounting facts an owner can use in spreadsheets, Power BI, and later Dataverse or agents. The epic is too large for one Spec Kit cycle, so it is split into independently-specifiable slices ([spec of specs](https://github.github.com/spec-kit/how-to/spec-of-specs.html)).

## Vision

A business owner can answer practical questions from their own FreeAgent data, on a repeatable schedule, inside tools they already use: what each bank account and credit card shows; what is unpaid (expenses, bills, and customer invoices when receivables matter); what sits on director loan or similar balance-sheet accounts; what changed since the previous snapshot; which transactions look like recurring costs. The output is something Excel, Power Query, Power BI, scripts, and later Dataverse or an agent can consume without fighting FreeAgent’s company export or raw API shape. FreeAgent remains the accounting system; Faircopy does not post, edit, or reconcile anything in FreeAgent.

## Non-goals

Faircopy does not post, edit, or reconcile anything in FreeAgent. It does not implement FreeAgent API or OAuth client code; it assumes a third-party .NET library supplies every read the slices need. It does not replace the owner’s planning workbook, absorb forecasts FreeAgent cannot know (next expected payment date, funding account for a renewal, annual-renewal assumptions, currency planning choices, exclusions to avoid double-counting card-funded expenses), or claim an official FreeAgent integration. Complete API coverage, a polished web UI, Dataverse, agents, and hosted tenant access are not part of the early slices.

## FreeAgent access boundary

Faircopy consumes accounting facts through an external third-party .NET library only. OAuth, HTTP, retries, pagination, rate limiting, and typed FreeAgent resource models live outside this repository. Creating or extending FreeAgent API access is out of scope for every slice.

Each roadmap entry lists which **FreeAgent resources** the slice needs. Satisfying those reads is the library’s responsibility. If a slice needs data the library cannot read yet, the slice is blocked on **upstream library work** (generic read operations), not on new HTTP code in Faircopy. A falsifier for any slice includes implementing required reads inside Faircopy instead of the library.

Maintainers may use [freeagent-dotnet](https://github.com/markheydon/freeagent-dotnet) as the intended library; that name does not need to appear in sub-specs.

**Status legend:** planned · in-progress · done

| ID | Sub-feature | Intent | Scope boundary | Depends on | Status | Sub-spec |
|----|-------------|--------|----------------|------------|--------|----------|
| R1 | First trustworthy extract | One company, read-only run with checkable balances, transaction table, snapshot, manifest | In: company, categories, bank accounts, per-account transactions, balances check, manifest. Deferred: expenses, bills, explanations, invoices, recurring, M365, hosted | — | planned | — |
| R2 | Unpaid and explained | Unpaid expenses and bills; explained versus unexplained transactions | In: expenses, bills, bank transaction explanations. Deferred: receivables, write-back, recurring | R1 | planned | — |
| R3 | Changes and recurring costs | Changes since previous snapshot; recurring-cost candidates; cashflow facts already in FreeAgent | In: snapshot diff, recurring identity where derivable. No forecasts or planning assumptions | R1, R2 | planned | — |
| R4 | Receivables | Unpaid customer invoices when receivables matter | In: invoices, contacts for naming. Optional; does not block R2/R3 | R1 | planned | — |
| R5 | Spreadsheet and Power BI | Same facts usable in spreadsheet workflow and Power BI | In: spreadsheet-oriented export and BI guidance. Deferred in slice: Dataverse, agents | R1, R2, R3 | planned | — |
| R6 | Dataverse and agents | Same facts in Dataverse and agent surfaces | **Do not specify** until maintainer judges views worth trusting. No new accounting meaning | R5 | planned | — |
| R7 | Hosted tenant access | Same facts from a Microsoft 365 Business tenant context | **Do not specify** until local views are trusted. No Entra, tenancy, or commercial model here | R5 | planned | — |

R1 is intentionally one slice: a connection-only slice would not answer whether extracted data can support balances owners check. Expenses and explanations stay out of R1 so the first specify cycle stays on the trust question.

### Slice detail (for `/speckit.specify`)

**R1 - First trustworthy extract**

- **User-visible result:** Checkable account balances plus an obvious partial run when something failed.
- **FreeAgent resources:** company; categories; bank accounts; bank transactions (per account).
- **Library must expose:** read operations for the resources above, and OAuth if configuration does not handle tokens elsewhere.
- **Would prove the slice wrong:** balances cannot be checked against FreeAgent; required reads are implemented in Faircopy; a skipped account or throttled run looks complete.

**R2 - Unpaid and explained**

- **User-visible result:** Lists of unpaid expenses and bills; transactions marked explained, unexplained, or unknown when explanations were not synced.
- **Library must expose:** expenses, bills, bank transaction explanations.
- **Would prove the slice wrong:** unpaid or explained status requires guessing; Faircopy adds bespoke API calls.

**R3 - Changes and recurring costs**

- **User-visible result:** What changed since the previous snapshot; costs that look recurring; cashflow line items that are already facts in FreeAgent (not forecasts).
- **Would prove the slice wrong:** a second run hides a change FreeAgent shows, invents a change, or presents planning assumptions as facts.

**R4 - Receivables**

- **User-visible result:** Unpaid customer invoices when receivables matter.
- **Library must expose:** invoices, contacts.
- **Would prove the slice wrong:** unpaid invoices require a private chart-of-accounts mapping only meaningful for one company.

**R5 - Spreadsheet and Power BI**

- **User-visible result:** Owners can open or connect the same facts in a spreadsheet workflow and Power BI without re-shaping raw API objects.
- **Specify only after** R1-R3 views have survived a real company.

**R6 / R7**

- Recorded so destinations are not forgotten. Run Spec Kit only after explicit maintainer go-ahead.

## v1 capabilities (behavioural, not a command grammar)

- Run a read-only retrieval from FreeAgent for one configured company.
- Keep a **dated snapshot** distinct from “latest sync” so history can be compared.
- Export a **tidy tabular** representation suitable for CSV and Power Query.
- Later: spreadsheet-oriented export (R5).
- Reports aimed at owner questions: current balances; unpaid expenses and bills (R2); changes since the previous snapshot (R3); recurring-cost candidates (R3). Nothing named after one company’s banks or cards.

## Facts, derived figures, snapshots, incremental runs

**Facts** are retrieved accounting records plus: stable source identity; source URL where available; retrieved-at; account; transaction date; description; normalised category name; signed amount; currency; explained status once R2 is in scope; a stable recurring identity only where one can be derived; FreeAgent source id.

**Derived figures** include balances, unpaid totals, recurring candidates, and period-over-period comparisons.

A **snapshot** is a dated set of facts an owner can compare later. The latest retrieval is not a substitute for that history.

An **incremental run** must avoid re-downloading entire history where possible while still noticing corrections and removals in FreeAgent. How change is detected is a plan-time decision, not fixed in this roadmap.

## Transaction table (target view)

Columns the slices aim at:

| Column | Notes |
|--------|--------|
| Account | Bank or card account |
| Transaction date | |
| Description | |
| Normalised category | Name from categories; no one-company semantics |
| Signed amount | Liability accounts use signs the owner sees in FreeAgent |
| Currency | No silent conversion |
| Explained status | Unknown until R2; then explained / unexplained |
| Recurring identity | Only when derivable from facts |
| FreeAgent source id | |
| FreeAgent source URL | Where available |
| Retrieved-at | |

## Correctness risks and manifest behaviour

| Risk | How the manifest or reconciliation should behave |
|------|--------------------------------------------------|
| Per-account transaction listing | Completeness means every configured account was attempted. A skipped account makes the run **partial**. |
| Explained versus unexplained | Until R2, status is **unknown**, not “reconciled”. After R2, unexplained stays visible. |
| Opening balances | Balance check states whether opening balance is included. If it cannot be tied to FreeAgent, **warn**; do not show a silent figure. |
| Credit-card sign | Liabilities labelled clearly; check uses the same sign as FreeAgent UI. |
| Foreign currency | Amount keeps its currency. No silent FX. Mixed-currency totals are a **warning**, not one blended number. |
| Director accounts | When the source distinguishes them, present separately from ordinary cash. No personal narrative in the repo. |
| Rate limits | Throttling stops the run; result is **partial** and says why. |
| Silent partial sync | Manifest carries company display name, retrieved-at, period, counts, warnings. Missing requested scope means partial; success means complete for requested scope. |

## Microsoft 365 sequence

| Phase | Roadmap | Status |
|-------|---------|--------|
| Tidy tables and CSV-friendly export | R1 onward | First |
| Spreadsheet workflow and Power BI | R5 | After local views survive real use |
| Dataverse and agents | R6 | **Not yet** - stable views required |
| Hosted tenant access | R7 | **Not yet** - stable views required |

## Security and release (public repo)

- Credentials stay on the machine that runs the tool; implementation docs must describe storage without committing secrets.
- Logs must not include secrets or full transaction descriptions by default; verbose logging is opt-in.
- Licence: MIT (see [LICENSE](LICENSE)).
- Samples and test fixtures use **synthetic** data only; no real company exports in git.

## Open decisions before R1

| Decision | Recommended default |
|----------|---------------------|
| First specify slice is R1 (not a thinner “connection only” slice) | Yes |
| Include categories in R1 | Yes - names only, no private chart meanings |
| Receivables in v1 trust path | No - use R4 when needed |
| Director balances | Separate presentation when the source account type says so |
| Planning assumptions | Stay in the owner’s workbook, outside Faircopy |
| Single company per configuration | Yes |
| Storage, snapshot mechanism, credential storage, command surface, library reference | Decide in R1 **plan** - simplest local option; do not assume a hosted database |
| Missing library read for a slice | Block slice; extend library upstream; never Faircopy-local API code |

## Linking sub-specs

When a slice runs through Spec Kit, its `spec.md` should open with:

```markdown
**Input**: Parent roadmap: `ROADMAP.md` → entry **R1**. <slice description from table>
```

Update this file’s **Sub-spec** column and **Status** as slices progress.
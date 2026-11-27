# Goals

**Project:** FreeAgent Faircopy  
**Owner:** Mark Heydon  
**Last updated:** 2026-11-27

---

## Why This Exists

FreeAgent’s API is built around FreeAgent’s own product workflow. It is awkward as a reporting source: resources are granular, bank transactions are retrieved per account rather than in one company-wide call, and there is no first-party connector that gives an owner a clean analytical copy of their books for Excel, Power BI, or agents.

A full company export is useful as an archive and a poor day-to-day source for cashflow, snapshots, or analysis. Hand-exported reports do not compound into history.

---

## Goals for v1.0

- **G1:** A business owner can answer practical questions from their own FreeAgent data on a repeatable schedule, inside tools they already use (spreadsheets, Power BI, scripts, and later Dataverse or agents).
- **G2:** FreeAgent stays read-only - Faircopy never posts, edits, or reconciles in FreeAgent.
- **G3:** Every run produces a manifest so partial extracts are obvious and balances can be checked against FreeAgent.
- **G4:** Reporting views answer owner questions, not mirrors of raw API objects.

---

## Success Looks Like

- Balances per bank account and credit card match what the owner can verify in FreeAgent.
- Unpaid expenses, bills, and (when needed) invoices are visible without manual export wrestling.
- Snapshots can be compared over time (“what changed since last run?”).
- CSV and later spreadsheet or BI outputs consume stable tables without re-learning the API shape.

---

## Kill Criteria

- The API and library cannot expose enough to compute trustworthy balances after a focused first slice (see [ROADMAP.md](ROADMAP.md) entry R1).
- OAuth or per-account transaction retrieval cannot be made reliable enough that partial runs are always visible, not silent.

---

## What This Is NOT For

(See also: [SCOPE.md](SCOPE.md))

- Replacing an owner’s cashflow or planning spreadsheet (assumptions stay outside Faircopy).
- Writing back to FreeAgent or acting as a hosted multi-tenant service in v1.
- Complete FreeAgent API coverage as an end in itself.

---

## Product boundary

| Layer | Responsibility |
| --- | --- |
| [freeagent-dotnet](https://github.com/markheydon/freeagent-dotnet) | Generic FreeAgent resource models, OAuth, HTTP, pagination, rate limits - all API access |
| **Faircopy** | Read-only sync, normalise into stable records, local store, snapshots, owner-facing views, exports |

Faircopy must not implement FreeAgent HTTP or OAuth client code. If a read is missing, extend the library upstream; do not add Faircopy-only API clients.

---

## Revision History

| Date | Change | Reason |
| --- | --- | --- |
| 2026-11-27 | Initial product goals | Repository customised from template |
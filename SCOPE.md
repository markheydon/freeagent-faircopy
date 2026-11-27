# Scope

**Project:** FreeAgent Faircopy  
**Last updated:** 2026-11-27

---

## In Scope - v1.0

- .NET tool, read-only towards FreeAgent.
- OAuth and local credential storage (documented when implemented).
- Single company per configuration.
- Sync of the smallest set of FreeAgent resources that answer owner questions, in use-case order (see [ROADMAP.md](ROADMAP.md)).
- Per-account bank transaction retrieval and pagination (API constraint).
- Incremental sync, dated snapshots, tabular export, and at least one balances report in the first milestone slice.
- All FreeAgent access via [freeagent-dotnet](https://github.com/markheydon/freeagent-dotnet) (or its successor package); generic endpoint gaps go upstream.
- Local-only secrets; no sample company data in the repository.
- Manifest on every run: company display name, retrieved-at, period, counts, warnings.
- Sequenced Microsoft 365 destinations: tidy tables and CSV first, spreadsheet workflow and Power BI next, Dataverse and agents only after views are stable.

---

## Out of Scope

Do not implement without an explicit scope change.

- Writing back to FreeAgent.
- Replacing an owner’s planning spreadsheet or encoding business-specific category meanings, pot mappings, or director narratives.
- A hosted multi-tenant service in early milestones (recorded as roadmap slice R7 for later).
- A polished web dashboard before the local data model has survived real use.
- Implementing FreeAgent API, OAuth, or resource HTTP clients inside this repository.
- Complete API coverage as a goal in itself.
- Claiming an official FreeAgent integration.

---

## Revision History

| Date | Change | Reason |
| --- | --- | --- |
| 2026-11-27 | Initial product scope | Repository customised from template |
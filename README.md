# FreeAgent Faircopy

A read-only bridge that turns FreeAgent into data you can query, snapshot, and use in Excel, Power BI, and agents.

FreeAgent remains the accounting system of record. Faircopy keeps a queryable local copy with history, friendly views, and exports. It does not post, edit, or reconcile anything in FreeAgent.

FreeAgent is a trademark of its owner. This tool is not an official FreeAgent integration; it describes what the software talks to.

## Roadmap

Product milestones and Spec Kit slices live in [ROADMAP.md](ROADMAP.md). Implementation starts from entry **R1** via `/speckit.specify` inside the Dev Container (Spec Kit is not required to read the roadmap).

## Quick start

In a dev environment with the .NET 10 SDK, or inside the [Dev Container](.devcontainer/devcontainer.json):

```bash
dotnet build Faircopy.slnx -c Release -warnaserror
dotnet test Faircopy.slnx -c Release --no-build
```

## Repository layout

| Path | Purpose |
|------|---------|
| `GOALS.md`, `SCOPE.md`, `CONVENTIONS.md` | Product and coding context for humans and agents |
| `ROADMAP.md` | Public feature roadmap and spec-of-specs slices |
| `AGENTS.md` | Operating rules for coding agents |
| `.agents/skills/` | Agent Skills (`SKILL.md` per folder) |
| `.cursor/rules/`, `.cursor/commands/` | Optional Cursor-specific rules and commands |
| `.devcontainer/` | Dev Container for local VS Code / GitHub Codespaces (includes Spec Kit) |
| `plan/` | Release and PR policy |
| `adr/` | Architectural decision records |

## Licence

MIT - see [LICENSE](LICENSE).
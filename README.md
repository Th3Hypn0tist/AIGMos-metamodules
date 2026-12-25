# AIGMos MetaModules backup

One-way source-definition backup from AIGMos 1.9. AIGMos remains the SSOT.
This repository is not a runtime dependency, package registry, or automatic
restore mechanism.

## Snapshot

- Source: `Th3Hypn0tist/AIGMos-1.9`
- Branch: `coderunner`
- Exact source commit: `63dc4a983f5b58274b7fed45aa194b96aa378f47`
- Date: 2026-12-25
- Packages: `coder`, `layout_editor`, `prompt_editor`, `routine_editor`, `studio`.

Original paths are retained relative to the AIGMos checkout:

- `library/metamodules/` — all current MetaModule packages, including the
  legacy Coder and composite Studio declarations.
- `system/library/views/` — the current selected Studio/editor originals.
- `system/library/routines/`, `prompts/`, `roles/` — Coder/CodeRunner
  definition sources; earlier vertical definitions are retained as evidence,
  not proof that they are selected by the normal runtime.

`backup-manifest.json` records the source commit and exact source Git blob
IDs of the copied files. The sources are copied unchanged; only this README
and the manifest are backup metadata.

Studio currently combines Layout, Routine and Prompt Editor in the local
development workbench. Role/Bot/Tool/MCP/Project/Chat and protected WebEngine
integration are not completed installed MetaModules yet. This snapshot is
not a release or a claim that runtime verification passed.

## Boundary

No runtime code, databases, STATE dumps, histories, credentials, machine
configuration, repository evidence or third-party System Library bundles
are included. A separate explicit owner restore/migration is required.
No reverse sync and no automatic execution or installation.

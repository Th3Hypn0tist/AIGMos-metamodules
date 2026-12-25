# AIGMos MetaModules backup

One-way source-definition backup from AIGMos 1.9. AIGMos remains the SSOT.
This repository is not a runtime dependency, package registry, or automatic restore mechanism.

## Snapshot

- Source: `Th3Hypn0tist/AIGMos-1.9`
- Branch: `coderunner`
- Exact source commit: `8ecc4e1448e02fc4e0e752ddf35be520d9aec0d4`
- Date: 2026-12-25
- Packages: `coder`, `layout_editor`, `mcp_editor`, `prompt_editor`, `routine_editor`, `studio`, `symbolic_memory`, `tool_editor`.
- Source files: 43.

Original paths are retained relative to the AIGMos checkout:

- `library/metamodules/` — all current MetaModule packages, including Coder and composite Studio.
- `system/library/views/` — the current selected Studio/editor originals, including the expanded workbench.
- `system/library/routines/`, `prompts/`, `roles/` — Coder/CodeRunner definition sources.
- `system/library/tools/README.md` — Tool definition library boundary.

`backup-manifest.json` records the source commit and exact source Git blob IDs of copied files.
Only this README and the manifest are backup metadata.

Studio's expanded local workbench includes Layout, Routine, Prompt, Tool, MCP and Symbolic Memory editors.
Tool definitions use the existing Tool V1 `#T` contract; MCP discovery is explicitly local and does not
grant model invocation authority; Symbolic Memory uses existing project-scoped STATE.
Role/Bot/Chat editors and protected WebEngine integration remain open. Existing installations require
explicit migration and selection of the additional library bindings. Runtime tests have not been run
for this snapshot.

## Boundary

No runtime code, databases, STATE dumps, histories, credentials, machine configuration, repository
evidence or third-party System Library bundles are included. A separate explicit owner restore/migration
is required. No reverse sync and no automatic execution or installation.

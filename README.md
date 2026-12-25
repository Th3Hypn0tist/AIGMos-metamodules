# AIGMos MetaModules backup

AIGMos remains the SSOT. This repository is a one-way source-definition backup, not a runtime dependency or an automatic installer.

- Source: `Th3Hypn0tist/AIGMos-1.9`, branch `coderunner`
- Exact source commit: `fd731502265048f79259aa58e48c6b78245e0954`
- Date: 2026-12-25
- Packages: `coder`, `layout_editor`, `mcp_editor`, `prompt_editor`, `routine_editor`, `studio`, `symbolic_memory`, `tool_editor`.
- Source files: 74.

Each MetaModule is a complete directory under `library/metamodules/`.
Its install plan selects the definitions; `views/` is only one part of a package.
Coder also contains its existing `routines/`, `prompts/` and `roles/`.
Studio composes independently installed editor packages. Its existing site/web assets are retained.
The v2 installer now selects views from the owning package, not the global System Library.
The selected `system/library/` definitions in this backup are the matching provisioning/bootstrap
copies required by the existing runtime and symbol-based Coder v1 installation; they do not
replace the owning packages. Copy complete directories, not individual install plans.
The manifest records exact source Git blob IDs. Only this README and manifest are backup metadata.

Existing local runtime capabilities remain prerequisites. The selected Coder v1 install still admits
only its named routines; other definitions are not automatically admitted. No automatic import,
execution, cross-project memory access or permissions are granted. Role/Bot/Chat authoring and
protected WebEngine integration remain open; tests are owner-run and have not been executed here.

No runtime code, databases, STATE dumps, histories, credentials, machine configuration, third-party
System Library bundles or automatic restore mechanism are included.

## Web-first increment

Six installed editor packages now contain exact local authoring document selections in web.json. The runtime changes live in AIGMos-1.9; see [owner setup and limitations](development/coderunner/WEB_FIRST_INCREMENT.md). Coder .cs source candidates are intentionally unadmitted until native cp/.cs migration. No runtime tests have been executed. The existing development/DECISIONS.md is backup-side owner decision documentation, not a copied source file.

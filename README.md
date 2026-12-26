# AIGMos MetaModules backup

AIGMos remains the SSOT. This repository is a one-way source-definition backup, not a runtime dependency or an automatic installer.

- Source: `Th3Hypn0tist/AIGMos-1.9`, branch `coderunner`
- Exact source commit: `76d33b002ee7bc8c063ddd4a1c1b85838b29e8f6`
- Date: 2026-12-26
- Packages: `alias_editor`, `coder`, `jeeves_chat`, `layout_editor`, `mcp_editor`, `prompt_editor`, `routine_editor`, `studio`, `symbolic_memory`, `tool_editor`.
- Source files: 96.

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

## Jeeves offline role

Coder includes the portable Jeeves role and chat routine sources. See [local setup](development/coderunner/JEEVES.md). The optional authenticated Coder development profile selects Jeeves in the Chat Editor role selector, with a separate chat alias and persistent history; local model weights and private history are deliberately not in this public backup. Normal Studio Q/Chat selection remains pending. Owner tests not run.

## Local chat and named SITE targets

The previous separate chat launcher has been retired. The normal instance now selects the Jeeves Chat MetaModule through a named WebEngine SITE. Ordinary WebEngine can select named read-only SITE roots. Protected generic projector and package installation integration remain pending; see the source notes. Owner tests not run.

## Jeeves Chat MetaModule

Complete `library/metamodules/jeeves_chat/` package, including the install plan, SITE template, exact selected role binding, portable role copy and native .cs candidate. Normal AIGMos BOOT uses the same Q service and WebEngine Expose; no separate chat process. See the [owner setup](development/coderunner/JEEVES.md). Owner tests remain pending.

## Live chat model selection

Jeeves package model selection is independently scoped to its STATE, with the
existing Q owner profile retained as boot fallback. The shared WebEngine uses
the installed local provider inventory and applies a model change without
restart or history reset. Source implementation and owner-run regressions are
in AIGMos-1.9; no runtime or private selected models/history is backed up.

## Provider Alias Editor increment

The complete alias_editor package defines a reusable provider alias panel. Jeeves
uses the same WebEngine projector for alias inventory and chat-specific provider/model
selection. Endpoint definitions remain offline owner operations within config/q.json;
there is no duplicate provider registry, private endpoint backup or runtime dependency.
Owner validation is pending.

## Tool and MCP authoring increment

The complete tool_editor, mcp_editor and Jeeves packages now include their
owned authoring scopes and reusable SITE panel definitions. Studio and Jeeves
share the JSON definition editor and existing CS validators. Manual MCP discovery
is not model invocation. No runtime, private MCP definitions or grants are backed up.
Owner validation is pending.


## Shared chat workspace

Jeeves uses the existing SITE-selected shared chat projector. Its source README documents the searchable installed-model picker, independent provider alias, and run settings. Runtime layout and styles remain in AIGMos-1.9; no private data or runtime code included. Owner browser and runtime validation pending.

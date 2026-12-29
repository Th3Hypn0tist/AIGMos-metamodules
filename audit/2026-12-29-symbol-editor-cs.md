# Symbol Editor — CS audit, 2026-12-29

Source: Th3Hypn0tist/AIGMos-1.9, coderunner; observed source blob IDs below. SSOT remains AIGMos-1.9. This is an audit note, not an installed package or locked contract.

Symbol Editor / Viewer is a reusable MetaModule with explicit resource binding. # hierarchical tree, $ flat named list, & ordered array. Viewer omits write bindings. Routine Editor composes this projection; test copies use ordinary cp and rebinding.

| Operation | Verified CS | Status |
|---|---|---|
| Browse | ls <symbol> | DIRECT |
| Typed hierarchy | ls <#symbol> --typed | DIRECT |
| Prefix search | ls <prefix>* | DIRECT |
| Read | get <symbol> | DIRECT |
| Inspect | cat <symbol> | DIRECT |
| Create/save | set <symbol> <JSON> | DIRECT |
| Delete | delete <symbol> | DIRECT |
| Copy | cp <source> <target> | DIRECT |
| Append | add <&symbol> <value> | DIRECT |
| Insert/remove/reorder array element | Not yet verified | OPEN |
| Move/rename symbol | Not yet verified; rename shares move semantics | OPEN |
| Import/export | Not yet verified | OPEN |

basic.py explicitly registers commands, not by scanning files. get/ls/cat read, set/add/delete/cp write. set/add/cp share publish: scoped publication, owner validator, owner writer or STATE. delete uses before_delete hook and STATE.delete. cp preserves typed values, including evaluated expression source when selected; no claim of recursive subtree copying. set parses JSON; legacy literal assignment also exists. add parses exactly two arguments, appends parsed value to & list; #/$ numeric-key objects append at max+1, preserving gaps. No insertion-at-index in add. ls supports typed # navigation, prefix wildcard, TER inventory and Expose inventory; exact adapter behavior still needs verification. cat also inspects TER runtime. Guarded STATE is the selected authorization boundary; end-to-end AC and REST admission remain to audit.

## Source evidence
All paths relative to system/library/commands/:
- basic.py: 607e0721019e0a396d57f58b5a1664bee64360fc
- add.py: 6f0d3715d0983cadf35d4ce1ff9a611d81a847f0
- set.py: be1f2c72aec0e32943e724e09b07527c1bddb55f
- get.py: 7447c43f2cfca0cc6b4f5d54b8c9cb6c6bc37bc9
- delete.py: c8d8b3fa40b7ce6d53681110306615cd6010ee12
- cp.py: 79191d9d32fe7d00a65533a1901382c75a309f44
- ls.py: 586a20db89be61e4783bcdcb9d26661398465051
- cat.py: 79fc1e7ea5c006d3120b4eba3938c059170bb58f

## Next audit
Verify complete registry selection, array transforms, move semantics, import/export, adapter navigation, REST/EXP admission and routine bindings. Do not classify unverified commands as missing. Every function requires a command; compose existing mechanisms before introducing new ones. No code changes or tests performed. Other initial packages (routine_editor, chat, studio) remain open.

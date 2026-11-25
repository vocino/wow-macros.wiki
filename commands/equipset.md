---
command: /equipset
aliases: []
syntax: "/equipset [conditions] <set name>"
args: "name of a saved Equipment Manager set"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /equipset

## What it does

Equips a whole saved Equipment Manager set by name in one line. The outfit-level sibling of [/equip](equip.md) / [/equipslot](equipslot.md): define the set once in the Equipment Manager UI, then swap to it from any macro.

## Syntax

```text
/equipset [conditions] <set name>
```

## Examples

```text
/equipset PvP Gear
/equipset [stance:1] Fury Set; [stance:3] Tank Set
```

## Edge cases

- The set must already exist in the Equipment Manager with exactly that name. Renaming the set breaks the macro.
- Same combat caveat as the other equip commands: secure and legal to call, but game rules block most mid-combat swaps.
- Accepts conditionals, so stance/form/modifier outfit swaps are one line per outfit.

## Common mistakes

- Referencing a set that was renamed or deleted. The line then silently does nothing.
- Expecting `/equipset` to create or update sets. It only equips; management happens in the UI.
- Using full-set swaps mid-combat and blaming the macro for the game's swap lock.

## Related commands

- [/equip](equip.md)
- [/equipslot](equipslot.md)
- [/use](use.md)

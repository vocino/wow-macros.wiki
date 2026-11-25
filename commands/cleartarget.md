---
command: /cleartarget
aliases: []
syntax: "/cleartarget [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /cleartarget

## What it does

Drops your current target, leaving you with no target. Used to guarantee a clean slate before a conditional re-target, and to stop accidental casts at a corpse or CC'd mob.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/cleartarget [conditions]
```

## Examples

```text
/cleartarget [dead]
/targetenemy [nodead]
```

```text
/cleartarget [mod:shift]
```

## Edge cases

- The standard `[dead]` + `/cleartarget` opener drops dead targets so the next line acquires something alive.
- Clearing with no target selected is a no-op.
- Does not touch focus. Dropping focus is [/clearfocus](clearfocus.md).

## Common mistakes

- Unconditional `/cleartarget` at the top of a damage macro, dropping the target you just spent a press acquiring.
- Expecting it to clear focus, mouseover state, or the targeting reticule. Target only; the reticule is [/stopspelltarget](stopspelltarget.md).

## Related commands

- [/target](target.md)
- [/targetexact](targetexact.md)
- [/clearfocus](clearfocus.md)
- [/stopspelltarget](stopspelltarget.md)

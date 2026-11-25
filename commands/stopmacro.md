---
command: /stopmacro
aliases: []
syntax: "/stopmacro [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/MACRO_stopmacro
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /stopmacro

## What it does

Halts the current macro at that line when its conditions match. Lines below never run on that press. The guard-clause primitive: check state up top, bail out early, run the body only when everything is right.

Secure command: accepts conditionals, works in combat. Stops the innermost macro only (matters when macros invoke each other via [/click](click.md) chains).

## Syntax

```text
/stopmacro [conditions]
```

## Examples

```text
/stopmacro [nodead,help][noexists]
/cast Healing Touch
```

```text
/stopmacro [combat]
/equip PvP Gear
```

```text
/stopmacro [@mouseover,help,nodead]
/cast [@player] Flash Heal
```

## Edge cases

- Unconditional `/stopmacro` ends the macro at that line every time; useful as a kill-switch while editing, pointless in a finished macro.
- `[]` (empty brackets) is always true, so `/stopmacro []` always stops.
- Only the innermost macro stops. In a [/click](click.md)-chained sequence, the outer macro continues after the clicked button returns.

## Common mistakes

- Inverting the condition: `/stopmacro [help]` above a heal stops exactly when you wanted to heal. Read the line as "stop WHEN this matches".
- Expecting it to stop another macro or the whole click chain. Innermost only.
- Using it to branch forward. For fallbacks, `;` clauses on the cast line itself are the idiom; `/stopmacro` is the guard at the gate.

## Related commands

- [/click](click.md)
- [/cast](cast.md)
- [/stopcasting](stopcasting.md)

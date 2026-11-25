---
command: /castrandom
aliases: []
syntax: "/castrandom [conditions] <spell-or-item-1, spell-or-item-2, ...>"
args: "comma-separated list of spells/items, one picked at random per press"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /castrandom

## What it does

Casts one randomly picked entry from a comma-separated list of spells or items per keypress.

> Currency flag (2026-11-25): the `Macro_commands` index still lists `/castrandom` under combat commands, but these random-cast commands are believed to have been removed from the game in the Cataclysm era. No removal source was inspected, so treat this page as historical: do not rely on `/castrandom` on a current client without an in-game test.

## Syntax

```text
/castrandom [conditions] <spell-or-item-1, spell-or-item-2, ...>
```

## Examples

```text
/castrandom Fireball, Frostbolt, Arcane Missiles
/castrandom [combat] Blood Fury, Berserking
```

## Edge cases

- Random means random: the same entry can repeat, and every entry must be usable standalone since any of them can be picked.
- GCD rules apply exactly as with [/cast](cast.md): one GCD effect per press.
- If the page is current for your client (Classic-era builds kept these commands longer than Retail is believed to), conditions apply to the whole line, not per entry.

## Common mistakes

- Using `/castrandom` on a client where it no longer exists and getting silence. If nothing happens, prefer [/cast](cast.md) lines with `;` fallbacks or [/castsequence](castsequence.md).
- Mixing it up with [/userandom](userandom.md): same idea, but `/userandom` prefers items on name conflicts while `/castrandom` documentation groups it with spell casting.

## Related commands

- [/userandom](userandom.md)
- [/cast](cast.md)
- [/castsequence](castsequence.md)

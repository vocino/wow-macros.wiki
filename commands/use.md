---
command: /use
aliases: []
syntax: "/use [conditions] <item name | item link | bagID slot | invSlotID | spell name>"
args: "item name or link, bag-and-slot pair, inventory slot ID, or spell name"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/MACRO_use
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /use

## What it does

Uses an item (trinket, potion, quest item) at the resolved target. Also accepts spell names, bag-and-slot pairs, and inventory slot IDs. When a spell and an item share a name, `/use` resolves the conflict in favor of the item (mirror image of [/cast](cast.md), which prefers the spell).

Secure command: accepts macro conditionals and works in combat.

## Syntax

```text
/use [conditions] <item name | item link | bagID slot | invSlotID | spell name>
```

You can Shift-click an item into the macro editor to insert its link.

## Examples

```text
/use 13
/use 14
/use [combat] Blood Fury; [combat] Berserking
/use Super Healing Potion
/cancelform
/use Super Healing Potion
```

(The `/cancelform` + potion pattern is the documented way to drink a potion while shapeshifted.)

## Edge cases

- Trinket slots are inventory slots 13 (upper) and 14 (lower), so `/use 13` fires the first trinket without naming it.
- One GCD-triggering use per press, same rule as [/cast](cast.md): a failed would-be-GCD use blocks later lines.
- Name conflicts resolve to the item. Use [/cast](cast.md) when you want the spell.
- Like `/cast`, `/use` cannot branch on cooldowns or charges; `[equipped:...]` only tests what type of gear is worn, not whether the item is ready.

## Common mistakes

- Naming an item when a same-named spell exists and getting the spell instead (use `/use`), or vice versa with `/cast`.
- Expecting `/use` to report or wait out a cooldown. It cannot test or display readiness beyond the normal button feedback plus [#show](show.md).
- Putting consumable uses after a GCD spell and expecting them to fire on the same press.

## Related commands

- [/cast](cast.md)
- [/castsequence](castsequence.md)
- [/userandom](userandom.md)
- [/usetoy](usetoy.md)
- [/equip](equip.md)
- [/stopmacro](stopmacro.md)

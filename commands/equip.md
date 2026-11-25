---
command: /equip
aliases: []
syntax: "/equip [conditions] <item name>"
args: "item name to equip into its default slot"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /equip

## What it does

Equips an item into its default equipment slot by name. Secure command: accepts conditionals, so one line per stance/form/shift state is the normal pattern.

Game rules still restrict most gear swaps while in combat, so a secure `/equip` line can be correctly written and still do nothing mid-fight. That is the game blocking the swap, not the macro failing.

## Syntax

```text
/equip [conditions] <item name>
```

## Examples

```text
/equip Sword of Awesomeness
/equip [stance:1] Two-Handed Axe; [stance:2] Sword and Board
```

## Edge cases

- Match by exact item name. Two weapons that both fit "weapon" slots dual-slot fail: equipping two same-type weapons needs explicit slot control via [/equipslot](equipslot.md).
- For slot-exact control (for example per-conditional-clause slots), use [/equipslot](equipslot.md); for whole saved outfits, use [/equipset](equipset.md).
- Accepts conditionals like any secure command.

## Common mistakes

- Expecting mid-combat weapon swaps to always work. Most combat swaps are blocked by game rules regardless of macro correctness.
- Using `/equip` for two same-slot weapons in one macro. The second equip lands in the same default slot logic; [/equipslot](equipslot.md) with explicit slot numbers is required.
- Misspelling the item name. There is no partial match; a wrong name silently does nothing.

## Related commands

- [/equipslot](equipslot.md)
- [/equipset](equipset.md)
- [/use](use.md)

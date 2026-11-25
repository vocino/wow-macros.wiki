---
command: /equipslot
aliases: []
syntax: "/equipslot [conditions] <slot#> <item name>"
args: "equipment slot number, then item name"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /equipslot

## What it does

Equips an item into an explicit equipment slot by number. The slot-aware sibling of [/equip](equip.md): required whenever two items compete for one default slot (for example two one-handed weapons) and whenever each conditional clause needs its own destination slot.

## Syntax

```text
/equipslot [conditions] <slot#> <item name>
```

The slot number is repeated per conditional clause: each clause carries its own `<slot#> <item>` pair.

## Examples

```text
/equipslot 16 Main-Hand Sword
/equipslot 17 Off-Hand Dagger
/equipslot [stance:1] 16 Two-Hander; [stance:2] 16 One-Hander
```

## Edge cases

- Slot numbers are inventory slot IDs (16 main hand, 17 off hand, 13/14 trinkets, and so on). A wrong number either fails or equips somewhere unintended, so verify IDs on your client.
- Same combat caveat as [/equip](equip.md): the command is secure and legal in combat, but game rules block most mid-combat swaps.
- Conditions apply per clause; each clause restates its slot.

## Common mistakes

- Omitting the slot number or putting the item first. The order is slot first, item second.
- Using `/equip` twice for a main/off-hand pair and wondering why the second overwrote the first. That pairing needs `/equipslot 16` / `/equipslot 17`.
- Assuming a silent no-op in combat means a typo. In combat it is usually the game refusing the swap.

## Related commands

- [/equip](equip.md)
- [/equipset](equipset.md)
- [/use](use.md)

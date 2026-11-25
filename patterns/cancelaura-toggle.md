---
pattern: cancelaura-toggle
class: Mage
spec: any
role: dps
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 72
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://wowpedia.fandom.com/wiki/Macro_commands"
---

# Cancelaura toggle

```macro
#showtooltip Ice Block
/cancelaura [mod:shift] Ice Block
/cast Ice Block
```

## What it does

Normal press casts Ice Block; Shift-press cancels the Ice Block aura early so
you can act again. One bind for in and out.

## Why it works

`/cancelaura` accepts secure conditions, so the Shift guard scopes cancellation
to deliberate presses. The `/cast` line is unconditional here because Ice Block
is self-only — no target check is needed, and toggling off never misfires at an
enemy.

## What it deliberately does not do

It does not decide when the danger has passed, does not cancel any other aura,
and does not chain a spell after the cancel — after Shift-cancel you press your
next spell yourself.

## Variations

- Paladin bubble: same shape with Divine Shield.
- Any self-buff re-cast fix: cancel then re-cast lines for aura-refresh bugs.

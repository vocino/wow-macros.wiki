---
pattern: focus-set-and-cc
class: Mage
spec: any
role: dps
versions: ["Retail", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 117
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_focus"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Focus set and CC

```macro
#showtooltip Polymorph
/focus [@mouseover,mod:alt][@focus,noexists]
/cast [@focus,harm,nodead][harm,nodead] Polymorph
```

## What it does

Alt-mouseover sets a new focus; otherwise the first press keeps an existing
focus or stores the current target. Every press then Polymorphs the focus, or
the current target when no focus is usable.

## Why it works

`/focus` accepts secure conditions: the mouseover-plus-Alt clause captures a
new focus on demand, while `[@focus,noexists]` backfills an empty focus slot
from the current target. The `/cast` line then uses the focus-first ordering
from the focus-interrupt family.

## What it deliberately does not do

It does not clear the focus (use `/clearfocus` separately), does not warn when
the focus dies, and does not chain CC across several enemies — one focus, one
spell, one press.

## Variations

- Swap Polymorph for Banish, Sap (with `[stealth]` guard), or Shackle Undead.
- A dedicated `/clearfocus [mod:ctrl]` line on a second macro keeps clearing
  deliberate.

> Classic Era has no `/focus`; this pattern needs Retail or Cataclysm Classic.

---
pattern: harm-help-dual
class: Druid
spec: any
role: hybrid
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 122
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_cast"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Harm / help dual spell

```macro
#showtooltip Moonfire
/cast [@mouseover,harm,nodead][harm,nodead] Moonfire; [@mouseover,help,nodead][help,nodead] Regrowth
```

## What it does

One button nukes enemies and heals allies: Moonfire on a hostile mouseover or
target, Regrowth on a friendly mouseover or target. Point at anything and press.

## Why it works

`harm` and `help` test targetability by harmful vs helpful spells, so exactly
one branch can match a given unit. The semicolon separates two commands on one
line; the first whose conditions hold fires and the other is skipped. This is
the canonical fallback example from the secure-options documentation.

## What it deliberately does not do

It does not compare health, pick Moonfire vs Regrowth by situation, or handle a
dead/unitless target — with no valid unit the macro quietly does nothing. It
casts at most one of the two spells per press (one-GCD rule).

## Variations

- Priest: Smite / Flash Heal. Paladin: Judgement / Flash of Light.
- Append `[]` empty clause behaviour is already covered: no match means no cast.

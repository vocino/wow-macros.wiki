---
pattern: startattack-weave
class: Paladin
spec: Retribution
role: dps
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 91
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_cast"
---

# Startattack weave

```macro
#showtooltip Crusader Strike
/startattack [harm,nodead]
/cast [harm,nodead] Crusader Strike
```

## What it does

Every press ensures melee auto-attack is running against a hostile living
target, then fires Crusader Strike. You never stand idle after switching
targets.

## Why it works

`/startattack` is off the global cooldown and idempotent: starting an already
running attack is harmless. The shared `[harm,nodead]` guard means neither line
fires at a corpse, a friend, or thin air, so the macro is safe to spam.

## What it deliberately does not do

It does not stop attack on CC (add `/stopattack [mod:shift]` for that), does
not pick targets, and does not queue the strike behind the swing timer — swing
timing stays outside macro control.

## Variations

- Any melee strike works: Sinister Strike, Bloodthirst, Raptor Strike.
- Ranged analogue: `/startattack` also starts wand/shoot where applicable.

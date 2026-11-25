---
pattern: mouseover-heal
class: any-healer
spec: any
role: heal
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 83
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_cast"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Mouseover heal

```macro
#showtooltip Regrowth
/cast [@mouseover,help,nodead][help,nodead][@player] Regrowth
```

## What it does

Casts Regrowth on the mouseover target when it is friendly and alive, else on
the current target when friendly and alive, else on yourself. One keypress heals
whoever you point at without changing targets.

## Why it works

`@mouseover` is a temporary target token: it redirects this one cast without
changing the player target. `help` checks the unit can receive helpful spells and
`nodead` excludes corpses. Clauses evaluate left to right with first match
winning, so `[@player]` is the always-true fallback.

## What it deliberately does not do

It does not check health, mana, buffs, range, or line of sight — macros cannot
branch on those. It does not pick the "best" heal or the lowest-health ally; it
casts exactly Regrowth on exactly the resolved unit.

## Variations

- Replace `Regrowth` with any single-target helpful spell (Flash Heal, Riptide).
- Drop `[@player]` to do nothing when neither mouseover nor target is healable.
- Add `[mod:alt,@player]` as an earlier clause for a forced self-cast key.

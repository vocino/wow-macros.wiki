---
pattern: stance-gap-closer
class: Warrior
spec: any
role: dps
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 65
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Stance gap closer

```macro
#showtooltip Charge
/cast [stance:1] Charge; [stance:3] Intercept
```

## What it does

Presses the stance-appropriate gap closer: Charge in Battle Stance, Intercept in
Berserker Stance. One button stays correct as you switch stances.

## Why it works

`stance:n` reads the current shapeshift/stance number via GetShapeshiftForm, a
static loadout fact the secure frame is allowed to know. The semicolon builds
two clauses; the first whose condition holds supplies the spell. No stance
change happens — the macro only branches on the stance you are already in.

## What it deliberately does not do

It does not switch stances for you and does not combine both gap closers in one
press. It also avoids `talent:`/`spec:` conditionals: `talent:` was removed in
10.0.0, so this pattern stays portable by branching on stance only.

## Variations

- Same shape for Execute-phase vs Svg: `[stance:1] Execute; [stance:2] Revenge`.
- Druid forms: `[form:1] Mangle; [form:3] Ferocious Bite` (verify form numbers
  via GetShapeshiftForm in game; exact values are not on the wiki pages).

---
pattern: pet-attack-follow
class: Hunter
spec: any
role: dps
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 91
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Pet attack / follow

```macro
#showtooltip Attack
/petattack [@mouseover,harm,nodead][harm,nodead]
/petfollow [mod:shift]
```

## What it does

Sends the pet to attack the mouseover enemy (or current target as fallback).
Holding Shift instead calls the pet back with `/petfollow`.

## Why it works

`/petattack` accepts secure conditions and sends the pet at the resolved unit;
`/petfollow` cancels the attack and recalls it. The second line only fires
while Shift is held, so a normal press never recalls accidentally.

## What it deliberately does not do

It does not toggle pet stances, manage autocast, or target another player's pet
— automatic targeting of other players' pets is blocked. It does not check pet
health, distance, or whether the pet can reach the target.

## Variations

- Add `/petdefensive` or `/petpassive` lines for stance control macros.
- `/petautocaston Claw` style lines manage autocast in a separate macro.
- Warlock version is identical; only the pet spells differ.

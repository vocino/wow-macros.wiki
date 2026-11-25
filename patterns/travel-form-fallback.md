---
pattern: travel-form-fallback
class: Druid
spec: any
role: hybrid
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 98
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://wowpedia.fandom.com/wiki/Macro_conditionals"
---

# Travel form fallback

```macro
#showtooltip Travel Form
/cast [swimming] Aquatic Form; [indoors] Cat Form; [outdoors] Travel Form
```

## What it does

One key picks the fastest legal form: swim form in water, Cat Form indoors,
Travel Form outdoors. No menus, no wrong-form errors.

## Why it works

`swimming`, `indoors`, and `outdoors` read player environment state through the
secure frame — static facts, not combat values, so branching on them is allowed.
First-match order puts the most specific environment (water) before the general
ones.

## What it deliberately does not do

It does not use `flying`/`flyable` (unneeded here; `flyable` is unreliable in
Wintergrasp per the wiki), does not handle shapeshift-cooldown edge cases, and
does not dismount you — pair with `/dismount` where needed.

## Variations

- Add `[combat]` early clause for a combat-only form (Bear Form).
- Ghost Wolf / Aspect style: same environment ladder, different class spells.

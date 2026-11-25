---
topic: castrandom-smart-rotation
status: anti-pattern
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_castsequence"
---

# Castrandom "smart rotation" macros

## What not to generate

```macro
/castrandom Fireball, Frostbolt, Arcane Missiles
```

as a one-button rotation that "picks whatever is best". (Also note: the
commands page still lists `/castrandom` and `/userandom`, but they are
suspected-stale Cataclysm-era removals — do not build on them at all.)

## Why it fails

Even where the commands parse, the choice is random — never "best". Random
selection cannot read cooldowns, procs, or resources, so the macro wastes
cooldowns and breaks planned sequences. And if the commands are in fact removed
in the running client, the lines do nothing.

## Correct alternative

Fixed-order `/castsequence` for predictable chains, or separate keys per spell
so the human picks:

```macro
#showtooltip Fireball
/castsequence reset=combat Fireball, Fireball, Frostbolt
```

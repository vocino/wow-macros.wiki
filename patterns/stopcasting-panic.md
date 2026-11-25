---
pattern: stopcasting-panic
class: any-caster
spec: any
role: dps
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 83
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_cast"
---

# Stopcasting panic button

```macro
#showtooltip Counterspell
/stopcasting [mod:shift]
/cast [harm,nodead] Counterspell
```

## What it does

Normal press interrupts the enemy target. Shift-press first aborts your own
cast, then interrupts — the panic key for when you are mid-cast and the enemy
starts something dangerous.

## Why it works

`/stopcasting` is off the global cooldown, so it never blocks the `/cast` line
that follows. The `[mod:shift]` guard keeps normal presses from pointlessly
cancelling your own casts; without it every interrupt would eat your current
spell.

## What it deliberately does not do

It does not decide for you whether your current cast is worth finishing, does
not queue the interrupt for the perfect moment, and does not work while
silenced — the `/cast` still needs a legal hostile target.

## Variations

- `/stopcasting` alone (no conditions) as a dedicated panic key.
- Pair with focus ordering: `/cast [@focus,harm,nodead][harm,nodead] ...`.

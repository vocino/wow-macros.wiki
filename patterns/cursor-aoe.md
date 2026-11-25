---
pattern: cursor-aoe
class: Shaman
spec: Restoration
role: heal
versions: ["Retail", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 54
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_cast"
  - "https://wowpedia.fandom.com/wiki/Macro_conditionals"
---

# Cursor AoE

```macro
#showtooltip Healing Rain
/cast [@cursor] Healing Rain
```

## What it does

Drops Healing Rain at the ground under the mouse pointer with no reticle click
— one press, spell lands where you point.

## Why it works

`@cursor` (added 7.1.0) is a temporary target token meaning "ground at the
pointer". It only redirects this cast and never moves the player target, so the
normal targeting flow is untouched.

## What it deliberately does not do

It does not choose where allies stand, does not check cooldowns, and does not
fall back to a different spell — a blind press can land the effect on empty
ground. Do not confuse `@cursor` (ground position) with `[cursor]` (the
unrelated UI conditional meaning "dragging an action button").

## Variations

- Any ground-targeted spell works: Flamestrike, Blizzard, Death and Decay.
- Add `[harm,nodead]` style guards only when the spell also needs a unit; for
  pure ground spells `@cursor` alone is the whole pattern.

> Classic Era has no `@cursor`; ground-target spells there need the manual
> reticle click.

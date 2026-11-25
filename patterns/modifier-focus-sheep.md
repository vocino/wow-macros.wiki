---
pattern: modifier-focus-sheep
class: Mage
spec: any
role: dps
versions: ["Retail", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 94
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_cast"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Modifier focus sheep

```macro
#showtooltip Polymorph
/cast [mod:shift,@focus,harm,nodead] Polymorph; [harm,nodead] Polymorph
```

## What it does

Normal press Polymorphs the current target; Shift-press Polymorphs the focus
target instead. One bind covers both jobs.

## Why it works

`mod:shift` reads the keyboard state at press time — allowed UI information —
and combines with the `@focus` target token by comma (logical AND) inside one
bracket. Without Shift the first clause fails and the plain-target clause fires.

## What it deliberately does not do

It does not set or clear the focus, does not check for break-on-damage auras,
and does not re-sheep automatically — crowd control still needs a human judging
each press.

## Variations

- `mod:ctrl` / `mod:alt` variants for arena1-3 style keys (verify unit ids in
  game; only `@focus` is confirmed on the inspected pages).
- Same shape for Hex, Fear, Cyclone, or any single-target CC.

> Classic Era has no `/focus`; this exact pattern needs Retail or Cataclysm
> Classic.

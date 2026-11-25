---
pattern: castsequence-opener
class: Paladin
spec: Retribution
role: dps
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 87
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_castsequence"
---

# Castsequence opener

```macro
#showtooltip Judgement
/castsequence reset=combat Judgement, Crusader Strike, Judgement
```

## What it does

Each press casts the next spell in the list: Judgement, then Crusader Strike,
then Judgement. Leaving combat resets the sequence back to the start.

## Why it works

`/castsequence` advances one entry per press along the secure path, so it is
combat-safe. `reset=combat` restarts the list when combat ends; a failed entry
sticks (does not advance) until it succeeds or the reset fires.

## What it deliberately does not do

It does not skip a spell on cooldown or pick the best available spell — a stuck
entry blocks the rest until it fires. It does not loop intelligently or react
to procs; it is a fixed order with a fixed reset.

## Variations

- `reset=target` restarts when you change targets (opening rotation per mob).
- `reset=5` restarts after 5 seconds without a press (timed chains).
- Keep lists short (2–4 entries); long chains jam on the first failure.

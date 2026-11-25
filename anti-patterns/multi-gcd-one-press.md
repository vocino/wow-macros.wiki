---
topic: multi-gcd-one-press
status: anti-pattern
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
---

# Multi-GCD one-press macros

## What not to generate

```macro
/cast Judgement
/cast Crusader Strike
/cast Templar's Verdict
```

expecting all three spells from one press.

## Why it fails

One press fires at most one GCD spell. Worse, a failed would-be-GCD `/cast`
blocks the later lines, so mashing this macro can wedge on the first spell
instead of falling through. Genuinely instant off-GCD spells are the only lines
that chain freely after a cast.

## Correct alternative

Use `/castsequence` for ordered presses, modifiers for choice, or just press
once per GCD:

```macro
#showtooltip Judgement
/castsequence reset=combat Judgement, Crusader Strike, Templar's Verdict
```

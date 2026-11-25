---
topic: unattended-autoplay
status: anti-pattern
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://warcraft.wiki.gg/wiki/Macro_FAQ"
  - "https://warcraft.wiki.gg/wiki/Secure_Execution_and_Tainting"
---

# Unattended autoplay

## What not to generate

Any macro, key-repeat tool, or `/click`-chain built so one press (or no press)
plays a rotation while the player is away: chained `/click` buttons across
action bars feeding `/castsequence` loops, auto-target plus auto-cast combos,
or hardware repeat holding the key down unattended.

## Why it fails

Macros run only on a human button press — unattended casting is blocked by
policy, and the 11.0.2 rule forbids real macros from `/click`-ing buttons that
run another macro, closing the classic chain loophole. Beyond failing, this is
the shape of automation the game actionably prohibits.

## Correct alternative

Keep the human in the loop: one deliberate press per action, with
`/castsequence` and modifiers only reducing buttons, never removing the player:

```macro
#showtooltip Crusader Strike
/startattack [harm,nodead]
/cast [harm,nodead] Crusader Strike
```

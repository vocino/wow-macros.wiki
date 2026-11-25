---
topic: aura-conditional-macros
status: anti-pattern
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://wowpedia.fandom.com/wiki/Macro_conditionals"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Aura-conditional macros

## What not to generate

```macro
/cast [hasbuff:Avenging Wrath] Hammer of Wrath; Crusader Strike
```

or any `[buff:...]`, `[debuff:...]`, `[aura:...]`, `[hasbuff]` test. Buff and
debuff presence is not on the conditional allowlist.

## Why it fails

Only `channeling[:spellName]` reads player cast state, and that is not aura
state — no conditional tests buffs or debuffs on any unit. The fabricated
keyword makes the clause unusable, so the macro cannot react to procs or
expiring effects.

## Correct alternative

Track the aura with the game's buff UI or WeakAuras and press accordingly, or
branch on something the frame may know (stance, modifier, target hostility):

```macro
#showtooltip Hammer of Wrath
/cast [mod:shift] Avenging Wrath; [harm,nodead] Hammer of Wrath
```

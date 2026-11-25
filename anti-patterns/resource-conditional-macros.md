---
topic: resource-conditional-macros
status: anti-pattern
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://wowpedia.fandom.com/wiki/Macro_conditionals"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Mana / resource-conditional macros

## What not to generate

```macro
/cast [mana>50] Flash of Light; Holy Light
```

or combo-point, rage, energy, rune, or holy-power guards. No resource value or
threshold is a macro conditional.

## Why it fails

Static loadout facts (`equipped:`, `known:`, `spec:`, `form:`) are readable;
live combat values (mana, combo points, rage) are not. The fake conditional
never evaluates, so the "efficient spell" branch is dead text and the macro
falls through unpredictably.

## Correct alternative

Give each cost tier its own key or modifier and manage resources yourself:

```macro
#showtooltip Holy Light
/cast [mod:shift] Flash of Light; Holy Light
```

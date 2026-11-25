---
topic: health-conditional-macros
status: anti-pattern
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://wowpedia.fandom.com/wiki/Macro_conditionals"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Health-conditional macros

## What not to generate

```macro
/cast [health<30] Lay on Hands; Flash of Light
```

or any `[health:...]`, `[hp:...]`, `[injured]` threshold. Health values and
thresholds are not testable conditionals.

## Why it fails

The closest real keywords are binary: `dead` (dead or not) and `help`/`harm`
(can receive the spell type or not). Neither reads a health number, so a
"heal the lowest" or "emergency-only" branch cannot be expressed. The bogus
clause never matches and the emergency spell never fires from it.

## Correct alternative

Use target-based fallbacks and let the human judge urgency:

```macro
#showtooltip Flash of Light
/cast [mod:shift,@player] Lay on Hands; [@mouseover,help,nodead][help,nodead] Flash of Light
```

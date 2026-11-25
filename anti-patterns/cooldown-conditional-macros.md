---
topic: cooldown-conditional-macros
status: anti-pattern
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://wowpedia.fandom.com/wiki/Macro_conditionals"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Cooldown-conditional macros

## What not to generate

```macro
/cast [cooldown-ready] Avenging Wrath; Crusader Strike
```

or any `[cooldown:...]`, `[ready:...]`, `[charges:...]` guard. No such
conditional exists — the allowlist has no cooldown test of any kind.

## Why it fails

The conditional list is closed: only listed keywords work, and cooldown state
is deliberately absent ("limited logic ... without trivializing the game").
The macro above fails to parse the bracket and never behaves as intended; at
best the clause is ignored, at worst the whole line misfires.

## Correct alternative

Put the cooldown on a modifier or a later `/castsequence` entry, and watch the
cooldown UI yourself:

```macro
#showtooltip Crusader Strike
/cast [mod:shift] Avenging Wrath; Crusader Strike
```

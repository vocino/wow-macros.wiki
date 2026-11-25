---
topic: wait-pause-macros
status: anti-pattern
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/Macro_FAQ"
---

# Wait / pause macros

## What not to generate

```macro
/cast Fireball
/wait 2
/cast Fireball
```

or any `/pause`, `/sleep`, `/delay`, `/in` variant. None of these commands
exist, and nothing equivalent is possible.

## Why it fails

A macro runs start to finish in a single frame on one button press. There is no
wait facility by design: timed automation without a human per action is exactly
what the secure model forbids. A long `/script` loop does not help either — it
freezes the client until it returns and still cannot cast mid-loop.

## Correct alternative

One press, one action. Use `/castsequence` for ordered multi-press chains, or
press the same macro once per GCD and let the human be the timer.

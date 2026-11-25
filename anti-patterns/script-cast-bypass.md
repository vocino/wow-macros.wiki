---
topic: script-cast-bypass
status: anti-pattern
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://warcraft.wiki.gg/wiki/MACRO_script"
  - "https://warcraft.wiki.gg/wiki/Secure_Execution_and_Tainting"
---

# Script cast bypass

## What not to generate

```macro
/script CastSpellByName("Fireball")
```

or any `/run` variant attempting to cast, use items, change action bars, or
retarget from Lua. Patch 9.1.5 explicitly protected more APIs from `/script`.

## Why it fails

`/script` executes tainted Lua: it may never trigger a protected effect such as
casting or targeting. The call is blocked (or errors in combat), and taint from
the attempt persists on that execution path until reload. There is no Lua
spelling that recovers what the secure path refuses.

## Correct alternative

Do the protected part with a secure slash command and keep Lua out of it:

```macro
#showtooltip Fireball
/cast [harm,nodead] Fireball
```

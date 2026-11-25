---
title: Protected functions and taint
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://warcraft.wiki.gg/wiki/Secure_Execution_and_Tainting"
  - "https://warcraft.wiki.gg/wiki/SecureActionButtonTemplate"
  - "https://warcraft.wiki.gg/wiki/RestrictedEnvironment"
  - "https://warcraft.wiki.gg/wiki/MACRO_script"
  - "https://warcraft.wiki.gg/wiki/Secret_Values"
---

# Protected functions and taint

## Definition

The client divides code into secure and tainted paths. Execution starts secure;
anything that touches addon-introduced code or data — including `/script` text
— becomes tainted, like sticky honey that never washes off until reload.
Protected functions (casting, targeting, protected-frame use) run only from
the secure path; a tainted call to one in combat errors out.

## Rules

- Macros typed into the macro UI run through Blizzard's secure path on a
  hardware event (keypress/click), so secure slash commands
  (`/cast`, `/use`, `/focus`, `/target`, `/castsequence`, `/stopmacro`,
  `/click`, pet and stance commands) are combat-safe.
- `/script` and `/run` execute tainted Lua: they cannot cast, use items, change
  action bars, or affect targeting. Patch 9.1.5 protected further APIs from
  direct `/script` calls.
- Post-hooking safely only with `hooksecurefunc` / `Frame:HookScript` (run
  after the original); never overwrite a secure function.
- Secure frames and attributes may only be created or changed out of combat
  (check `InCombatLockdown()`); protection spreads to parents and anchors and
  is permanent.
- Macros are capped at 255 characters; the sanctioned overflow is a
  `/click`-chain across action-bar buttons — except that since 11.0.2 a real
  macro may not `/click` a button that runs another macro.
- Current Retail adds the Secret Values model (12.0.0+): combat, encounter,
  and unit-identity APIs return secrets that tainted code may store and pass
  but never compare, do arithmetic on, or branch on — violations are immediate
  Lua errors.

## Examples

Secure: the keypress travels Blizzard's path, so this interrupts in combat:

```macro
#showtooltip Counterspell
/cast [@focus,harm,nodead][harm,nodead] Counterspell
```

Tainted: identical-looking intent through Lua is blocked:

```macro
/script CastSpellByName("Counterspell")
```

## What breaks it

- Calling protected effects from `/script`, addons deciding spells or targets
  at runtime, or overriding secure functions instead of post-hooking.
- Touching secure frames or bindings while in combat.
- Chaining macros through `/click`-to-macro (blocked since 11.0.2).
- Macro-initiated chat in encounters (restricted since 12.0.1).

## Related pages

- `gcd-and-one-spell-rule.md` — the one-GCD limit the secure path enforces.
- `../anti-patterns/script-cast-bypass.md` — the bypass that cannot work.
- `../anti-patterns/unattended-autoplay.md` — why automation stays blocked.
- `../patterns/focus-set-and-cc.md` — secure-path focus plus cast done right.

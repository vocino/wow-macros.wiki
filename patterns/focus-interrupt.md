---
pattern: focus-interrupt
class: any-interrupter
spec: any
role: dps
versions: ["Retail", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25 (not tested in game)"
char_count: 78
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_cast"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
---

# Focus interrupt

```macro
#showtooltip Counterspell
/cast [@focus,harm,nodead][harm,nodead] Counterspell
```

## What it does

Interrupts the focus target when it is hostile and alive; otherwise interrupts
the current target under the same conditions. Lets you lock down a second caster
without ever targeting it.

## Why it works

`@focus` is a stored unit id set by `/focus` and readable as a temporary target
token. `harm` verifies the unit can be hit by harmful spells, `nodead` excludes
corpses. First-match-wins ordering makes focus the priority and target the
fallback; with no focus set, the first clause fails and the second handles it.

## What it deliberately does not do

It does not set the focus for you (see `focus-set-and-cc`), does not check
whether the enemy is casting, and does not wait for a cast to interrupt —
macros cannot read cast state or pause.

## Variations

- Swap `Counterspell` for Kick, Pummel, Wind Shear, or any interrupt.
- Add `[mod:shift,@mouseover,harm,nodead]` as the first clause for a mouseover
  interrupt key.
- Works as a template for any focus-priority hostile spell (Spell Lock, Silence).

> Classic Era has no `/focus` and no `focus` unit id; use the plain-target
> clause there instead.

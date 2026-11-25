---
conditional: overridebar
syntax: "[overridebar]"
allowed_values: none
tests: UI (override bar replacing main bar)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `overridebar`

## What it tests

Whether an override bar is replacing your main action bar. Evaluated against the UI, not any unit. Negate with `nooverridebar`.

## Syntax

`[overridebar]` — no arguments.

## Examples

```text
/cast [overridebar] Override Spell A; Regular Spell
/stopmacro [nooverridebar]
```

## What it cannot test

`overridebar` only reports override-bar presence. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [possessbar](possessbar.md) — possess bar visible
- [shapeshift](shapeshift.md) — temp shapeshift bar
- [bonusbar](bonusbar.md) — bonus bar visible
- [actionbar](actionbar.md) — main bar page shown

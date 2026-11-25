---
conditional: possessbar
syntax: "[possessbar]"
allowed_values: none
tests: UI (possess bar visibility)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `possessbar`

## What it tests

Whether a possess bar is visible. Evaluated against the UI, not any unit. Negate with `nopossessbar`.

## Syntax

`[possessbar]` — no arguments.

## Examples

```text
/cast [possessbar] Possess Spell A; Regular Spell
/stopmacro [nopossessbar]
```

## What it cannot test

`possessbar` only reports possess-bar visibility. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [overridebar](overridebar.md) — override bar replacing main bar
- [shapeshift](shapeshift.md) — temp shapeshift bar
- [bonusbar](bonusbar.md) — bonus bar visible
- [vehicleui](vehicleui.md) — vehicle UI active

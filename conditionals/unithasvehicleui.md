---
conditional: unithasvehicleui
syntax: "[unithasvehicleui]"
allowed_values: none
tests: temporary target (default @target)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `unithasvehicleui`

## What it tests

Whether the temporary target (default `@target`) exists and is in a vehicle with a vehicle UI (roughly `UnitInVehicle`). Negate with `nounithasvehicleui`.

## Syntax

`[unithasvehicleui]` — no arguments.

## Examples

```text
/cast [nounithasvehicleui] Fireball
/stopmacro [unithasvehicleui]
```

## What it cannot test

`unithasvehicleui` only reports vehicle-UI state of the target. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [exists](exists.md) — existence only
- [vehicleui](vehicleui.md) — vehicle UI active on your own UI
- [canexitvehicle](canexitvehicle.md) — you can exit your vehicle

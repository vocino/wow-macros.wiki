---
conditional: vehicleui
syntax: "[vehicleui]"
allowed_values: none
tests: UI (vehicle UI active)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `vehicleui`

## What it tests

Whether a vehicle UI is active on your screen. Evaluated against the UI, not any unit. Negate with `novehicleui`.

Distinct from `unithasvehicleui` (the *target* is in a vehicle) and `canexitvehicle` (you can exit your vehicle).

## Syntax

`[vehicleui]` — no arguments.

## Examples

```text
/cast [vehicleui] Vehicle Ability 1
/stopmacro [novehicleui]
```

## What it cannot test

`vehicleui` only reports vehicle-UI presence. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [unithasvehicleui](unithasvehicleui.md) — target in a vehicle
- [canexitvehicle](canexitvehicle.md) — you can exit your vehicle
- [overridebar](overridebar.md) — override bar replacing main bar

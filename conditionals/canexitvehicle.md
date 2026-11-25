---
conditional: canexitvehicle
syntax: "[canexitvehicle]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `canexitvehicle`

## What it tests

Whether you are in a vehicle that you are able to exit. Always evaluated against the player. Negate with `nocanexitvehicle`.

## Syntax

`[canexitvehicle]` — no arguments.

## Examples

```text
/leavevehicle [canexitvehicle]
/stopmacro [canexitvehicle]
```

## What it cannot test

`canexitvehicle` only reports whether vehicle exit is available. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [unithasvehicleui](unithasvehicleui.md) — target in a vehicle
- [vehicleui](vehicleui.md) — vehicle UI active on your UI

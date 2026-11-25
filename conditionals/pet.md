---
conditional: pet
syntax: "[pet:name] or [pet:family]"
allowed_values: hunter pet name or pet family per UnitCreatureFamily("pet")
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `pet`

## What it tests

Whether your active hunter pet matches the given name or family (per `UnitCreatureFamily("pet")`). Tests your pet loadout, not pet-battle state. Negate with `nopet`.

Do not confuse with `petbattle` (whether you are in a pet battle) or the `@pet` unit token (not named on the inspected source pages).

## Syntax

`[pet:name]` or `[pet:family]`.

## Examples

```text
/cast [pet:Wolf] Furious Howl
/stopmacro [nopet:Cat]
```

## What it cannot test

`pet` only reports pet name/family loadout. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It says nothing about pet health, happiness, or ability cooldowns.

## Related conditionals

- [petbattle](petbattle.md) — in a pet battle (unrelated state)

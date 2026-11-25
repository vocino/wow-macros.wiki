---
conditional: petbattle
syntax: "[petbattle]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `petbattle`

## What it tests

Whether you are in a pet battle (roughly `C_PetBattles.IsInBattle`). Always evaluated against the player. Negate with `nopetbattle`.

Unrelated to `pet:name` (hunter pet loadout).

## Syntax

`[petbattle]` — no arguments.

## Examples

```text
/stopmacro [petbattle]
/cast [nopetbattle] Hunter's Mark
```

## What it cannot test

`petbattle` only reports pet-battle state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [pet](pet.md) — hunter pet name/family (unrelated loadout state)
- [combat](combat.md) — regular in-combat state

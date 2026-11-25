---
conditional: pvpcombat
syntax: "[pvpcombat]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: added 7.3.0 (2017-08-29)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `pvpcombat`

## What it tests

Whether PvP talents are usable (you are in PvP combat). Always evaluated against the player. Negate with `nopvpcombat`. Added in patch 7.3.0.

## Syntax

`[pvpcombat]` — no arguments.

## Examples

```text
/cast [pvpcombat] Gladiator's Medallion
/cast [pvpcombat] Duel; Frostbolt
```

## What it cannot test

`pvpcombat` only reports PvP-talent usability. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [combat](combat.md) — regular in-combat state

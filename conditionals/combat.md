---
conditional: combat
syntax: "[combat]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `combat`

## What it tests

Whether you are in combat (roughly `InCombatLockdown` / `UnitAffectingCombat("player")`). Negate with `nocombat`.

## Syntax

`[combat]` — no arguments.

## Examples

```text
/cast [combat] Attack; Sneak
/cast [nocombat] Stealth
/stopmacro [combat]
```

## What it cannot test

`combat` is a binary in/out-of-combat flag. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It does not distinguish PvE from PvP combat (see `pvpcombat` for PvP-talent usability).

## Related conditionals

- [stealth](stealth.md) — stealth state
- [pvpcombat](pvpcombat.md) — PvP talents usable
- [resting](resting.md) — rested zone

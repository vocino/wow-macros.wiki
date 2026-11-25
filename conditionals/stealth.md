---
conditional: stealth
syntax: "[stealth]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `stealth`

## What it tests

Whether you are stealthed (roughly `IsStealthed`). Always evaluated against the player. Negate with `nostealth`.

## Syntax

`[stealth]` — no arguments.

## Examples

```text
/cast [stealth] Ambush; Sinister Strike
/cast [nostealth] Stealth
```

## What it cannot test

`stealth` only reports stealth state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. Stealth-detection level or remaining stealth duration is not visible.

## Related conditionals

- [combat](combat.md) — in-combat state
- [form](form.md) — shapeshift form

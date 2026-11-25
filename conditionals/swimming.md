---
conditional: swimming
syntax: "[swimming]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `swimming`

## What it tests

Whether you are submerged/swimming (roughly `IsSubmerged`). Always evaluated against the player. Negate with `noswimming`.

## Syntax

`[swimming]` — no arguments.

## Examples

```text
/cast [swimming] Aquatic Form; Travel Form
/cast [noswimming] Charge
```

## What it cannot test

`swimming` only reports submerged state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. Breath remaining is not visible.

## Related conditionals

- [indoors](indoors.md) / [outdoors](outdoors.md) — location state
- [mounted](mounted.md) — mounted state

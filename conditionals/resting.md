---
conditional: resting
syntax: "[resting]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `resting`

## What it tests

Whether you are in a rested zone (roughly `IsResting`). Always evaluated against the player. Negate with `noresting`.

## Syntax

`[resting]` — no arguments.

## Examples

```text
/cast [resting] Hearthstone Setup; Combat Buff
/stopmacro [resting]
```

## What it cannot test

`resting` only reports rested-zone state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [indoors](indoors.md) / [outdoors](outdoors.md) — location state
- [combat](combat.md) — in-combat state

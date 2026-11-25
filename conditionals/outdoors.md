---
conditional: outdoors
syntax: "[outdoors]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `outdoors`

## What it tests

Whether you are outdoors (roughly `IsOutdoors`). Always evaluated against the player. Negate with `nooutdoors`.

## Syntax

`[outdoors]` — no arguments.

## Examples

```text
/cast [outdoors] Travel Form; Cat Form
/cast [outdoors] Flying Mount; Ground Mount
```

## What it cannot test

`outdoors` only reports outdoor state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [indoors](indoors.md) — mirror image
- [flyable](flyable.md) — flying allowed in the area
- [mounted](mounted.md) — mounted state

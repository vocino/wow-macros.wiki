---
conditional: flying
syntax: "[flying]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `flying`

## What it tests

Whether you are mounted (or in flight form) AND airborne (roughly `IsFlying`). Always evaluated against the player. Negate with `noflying`.

## Syntax

`[flying]` — no arguments.

## Examples

```text
/cast [flying] Aerial Skill; Ground Skill
/stopmacro [noflying]
```

## What it cannot test

`flying` only reports mounted-and-airborne state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. Zone permission is `flyable`, not `flying`.

## Related conditionals

- [mounted](mounted.md) — mounted state (ground or air)
- [flyable](flyable.md) — flying allowed in the area
- [advflyable](advflyable.md) — advanced flying available

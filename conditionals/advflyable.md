---
conditional: advflyable
syntax: "[advflyable]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: added 10.0.7 (2023-03-21)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `advflyable`

## What it tests

Whether you are in an area where advanced flying (Dragonriding) is available (roughly `IsAdvancedFlyableArea`). Always evaluated against the player. Negate with `noadvflyable`.

## Syntax

`[advflyable]` — no arguments.

## Examples

```text
/cast [advflyable] Dragonriding Mount; Regular Flying Mount
/stopmacro [noadvflyable]
```

## What it cannot test

`advflyable` only reports zone capability for advanced flying. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It does not report whether you are currently airborne (see `flying`).

## Related conditionals

- [flyable](flyable.md) — regular flying allowed in the area
- [flying](flying.md) — mounted/flight form and airborne
- [mounted](mounted.md) — mounted state

---
conditional: flyable
syntax: "[flyable]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `flyable`

## What it tests

Whether the area allows flying. Always evaluated against the player. Negate with `noflyable`. Caveat from the source page: UNRELIABLE in Wintergrasp.

## Syntax

`[flyable]` — no arguments.

## Examples

```text
/cast [flyable] Flying Mount; Ground Mount
/stopmacro [noflyable]
```

## What it cannot test

`flyable` only reports zone capability. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It does not report whether you are airborne (see `flying`) or Dragonriding-capable (see `advflyable`).

## Related conditionals

- [advflyable](advflyable.md) — advanced flying available
- [flying](flying.md) — mounted/flight form and airborne
- [outdoors](outdoors.md) / [indoors](indoors.md) — indoor/outdoor state

---
conditional: mounted
syntax: "[mounted]"
allowed_values: none
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `mounted`

## What it tests

Whether you are mounted (roughly `IsMounted`). Always evaluated against the player. Negate with `nomounted`.

## Syntax

`[mounted]` — no arguments.

## Examples

```text
/dismount [mounted]
/cast [nomounted] Travel Form
```

## What it cannot test

`mounted` only reports mounted state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It does not report airborne status (see `flying`).

## Related conditionals

- [flying](flying.md) — mounted and airborne
- [flyable](flyable.md) — flying allowed in the area
- [indoors](indoors.md) / [outdoors](outdoors.md) — where mounts are usable

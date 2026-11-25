---
conditional: exists
syntax: "[exists]"
allowed_values: none
tests: temporary target (default @target)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `exists`

## What it tests

Whether the temporary target (default `@target`) exists. True when there is a unit in the targeting slot. Negate with `noexists`.

## Syntax

`[exists]` — no arguments.

## Examples

```text
/cast [@focus,exists,nodead] Regrowth; Rejuvenation
/stopmacro [noexists]
/cast [exists,harm] Moonfire
```

## What it cannot test

`exists` only reports whether a unit exists in the targeting slot. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It says nothing about dead/alive (see `dead`), friend/foe (see `help`/`harm`), or group membership (see `party`/`raid`).

## Related conditionals

- [dead](dead.md) — exists and dead
- [help](help.md) / [harm](harm.md) — exists and targetable by helpful/harmful spells
- [party](party.md) / [raid](raid.md) — exists and in party/raid
- [unithasvehicleui](unithasvehicleui.md) — exists and in a vehicle

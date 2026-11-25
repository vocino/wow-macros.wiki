---
conditional: raid
syntax: "[raid]"
allowed_values: none
tests: temporary target (default @target)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `raid`

## What it tests

Whether the temporary target (default `@target`) exists and is in your raid (roughly `UnitInRaid`). Tests the target, not your own grouped state. Negate with `noraid`.

## Syntax

`[raid]` — no arguments.

## Examples

```text
/cast [raid,help,nodead] Chain Heal
/cast [@mouseover,help][raid] Regrowth
```

## What it cannot test

`raid` only reports raid membership of the target. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [party](party.md) — same test for party membership
- [group](group.md) — your own grouped state (`group`, `group:party`, `group:raid`)
- [help](help.md) — helpful-targetability

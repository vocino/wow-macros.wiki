---
conditional: dead
syntax: "[dead]"
allowed_values: none
tests: temporary target (default @target)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `dead`

## What it tests

Whether the temporary target (default `@target`) exists and is dead (roughly `UnitIsDeadOrGhost`). Negate with `nodead` (alive).

## Syntax

`[dead]` — no arguments.

## Examples

```text
/cast [dead] Resurrection; Heal
/cast [@focus,help,nodead] Regrowth
```

## What it cannot test

`dead` is a binary dead/alive flag. It cannot test cooldown, aura (buff/debuff), health values or thresholds, mana or any other resource, or rotation priority. Use `nodead` to require a living unit; anything finer (how hurt, what debuffs) is untestable.

## Related conditionals

- [exists](exists.md) — existence only
- [help](help.md) / [harm](harm.md) — targetability

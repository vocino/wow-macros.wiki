---
conditional: party
syntax: "[party]"
allowed_values: none
tests: temporary target (default @target)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `party`

## What it tests

Whether the temporary target (default `@target`) exists and is in your party (roughly `UnitInParty`). Note: `party` EXCLUDES yourself; it tests the target, not your own grouped state. Negate with `noparty`.

Do not confuse with `group:party`, which tests whether *you* are in a party.

## Syntax

`[party]` — no arguments.

## Examples

```text
/cast [party,help,nodead] Healing Surge
/cast [@mouseover,help][party] Regrowth
```

## What it cannot test

`party` only reports party membership of the target. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [raid](raid.md) — same test for raid membership
- [group](group.md) — your own grouped state (`group`, `group:party`, `group:raid`)
- [help](help.md) — helpful-targetability

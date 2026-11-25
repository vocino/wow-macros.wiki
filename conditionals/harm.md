---
conditional: harm
syntax: "[harm]"
allowed_values: none
tests: temporary target (default @target)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `harm`

## What it tests

Whether the temporary target (default `@target`) exists and can be targeted by harmful spells (roughly `UnitCanAttack`). Negate with `noharm`.

## Syntax

`[harm]` — no arguments.

## Examples

```text
/cast [@mouseover,harm][harm] Moonfire
/cast [harm] Shadow Word: Pain; [help] Power Word: Shield
```

## What it cannot test

`harm` only reports harmful-targetability. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It cannot tell you whether the target already has your dot, how much health it has, or whether your nuke is off cooldown.

## Related conditionals

- [help](help.md) — mirror image (helpful-targetable)
- [exists](exists.md) — existence only
- [dead](dead.md) — combine as `[harm,nodead]` for a living enemy

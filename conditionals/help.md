---
conditional: help
syntax: "[help]"
allowed_values: none
tests: temporary target (default @target)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `help`

## What it tests

Whether the temporary target (default `@target`) exists and can be targeted by helpful spells (roughly `UnitCanAssist`). Negate with `nohelp`.

## Syntax

`[help]` — no arguments.

## Examples

```text
/cast [@mouseover,help][@focus,help,nodead][@player,mod:alt] Regrowth; Rejuvenation
/cast [help] Flash Heal; [harm] Smite
```

## What it cannot test

`help` only reports helpful-targetability. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. A `help` target may still be dead, out of range, or missing the aura you care about — none of that is visible to macros.

## Related conditionals

- [harm](harm.md) — mirror image (harmful-targetable)
- [exists](exists.md) — existence only
- [dead](dead.md) — combine as `[help,nodead]` for a living ally

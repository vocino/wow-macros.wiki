---
conditional: channeling
syntax: "[channeling] or [channeling:spellName]"
allowed_values: optional spell name (e.g. channeling:Mind Flay)
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `channeling`

## What it tests

Whether you are channeling a spell — any spell with bare `[channeling]`, or a named spell with `[channeling:spellName]` (roughly `UnitChannelInfo("player")`). This reads your cast state, not auras. Negate with `nochanneling`.

## Syntax

`[channeling]` or `[channeling:spellName]`.

## Examples

```text
/stopmacro [channeling]
/stopcasting [channeling:Arcane Missiles]
/cast [nochanneling] Mind Flay
```

## What it cannot test

`channeling` only reports your own channel state. It cannot test cooldown, aura (buff/debuff) presence on any unit, health, mana or any other resource, or rotation priority. A named-spell check is a cast-state read, not an aura check.

## Related conditionals

- [combat](combat.md) — in-combat state
- [stealth](stealth.md) — stealth state

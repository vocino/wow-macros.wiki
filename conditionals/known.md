---
conditional: known
syntax: "[known:name] or [known:spellID]"
allowed_values: spell name or numeric spell ID
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: added 10.0.2 (2022-11-15)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `known`

## What it tests

Whether you know the named spell (by name or spell ID; roughly `GetSpellInfo` / `IsPlayerSpell`). Always evaluated against the player. Also works with `#showtooltip`. Negate with `noknown`. Added in patch 10.0.2.

## Syntax

`[known:name]` or `[known:spellID]`.

## Examples

```text
/cast [known:12345] Some Talent Spell; Fallback Spell
#showtooltip [known:My Spell] My Spell
/stopmacro [noknown:44544]
```

## What it cannot test

`known` only reports whether a spell is in your book. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. A known spell may still be on cooldown, unusable for lack of resources, or inapplicable to your target.

## Related conditionals

- [spec](spec.md) — active specialization
- [equipped](equipped.md) — gear state (other static loadout state)

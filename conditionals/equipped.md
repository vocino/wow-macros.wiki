---
conditional: equipped
syntax: "[equipped:type] (alias [worn:type])"
allowed_values: item type per ItemType (type e.g. weapon, subtype e.g. sword)
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `equipped` (alias `worn`)

## What it tests

Whether an item of the given type is equipped on you (roughly `IsEquippedItemType`). `worn` is an alias. Always evaluated against the player. Negate with `noequipped`.

## Syntax

`[equipped:type]` where type is an item type per the ItemType listing (type e.g. `weapon`, subtype e.g. `sword`). Exact value enumeration lives on the linked ItemType API page, not the conditionals page.

## Examples

```text
/cast [equipped:Shields] Shield Slam
/cast [worn:Sword] Riposte
/stopmacro [noequipped:Weapon]
```

## What it cannot test

`equipped` only reports static gear state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It does not read item stats, durability, or proc state.

## Related conditionals

- [known](known.md) — spell known (static loadout state)
- [spec](spec.md) — active specialization
- [form](form.md) — shapeshift form

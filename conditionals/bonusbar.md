---
conditional: bonusbar
syntax: "[bonusbar] or [bonusbar:n]"
allowed_values: optional bonus-bar index n
tests: UI (bonus bar visibility)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `bonusbar`

## What it tests

Whether a bonus action bar is visible, optionally a specific bonus bar `n`. Evaluated against the UI, not any unit. Negate with `nobonusbar`.

## Syntax

`[bonusbar]` or `[bonusbar:n]`.

## Examples

```text
/cast [bonusbar] Bonus Spell; Regular Spell
/stopmacro [nobonusbar]
```

## What it cannot test

`bonusbar` only reports bonus-bar visibility. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [actionbar](actionbar.md) — main bar page shown
- [overridebar](overridebar.md) — override bar
- [possessbar](possessbar.md) — possess bar
- [extrabar](extrabar.md) — extra action button

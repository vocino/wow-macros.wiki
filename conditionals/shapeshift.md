---
conditional: shapeshift
syntax: "[shapeshift]"
allowed_values: none
tests: UI (temporary shapeshift bar replacing main bar)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `shapeshift`

## What it tests

Whether a temporary shapeshift bar is replacing your main action bar. Evaluated against the UI, not any unit. Negate with `noshapeshift`.

This is UI state (which bar is shown), distinct from `form`/`stance` (which form number you are in).

## Syntax

`[shapeshift]` — no arguments.

## Examples

```text
/cast [shapeshift] Shapeshift-Bar Spell; Regular Spell
/stopmacro [noshapeshift]
```

## What it cannot test

`shapeshift` only reports temp-bar presence. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [form](form.md) — shapeshift form number (player state, not UI state)
- [overridebar](overridebar.md) — override bar replacing main bar
- [possessbar](possessbar.md) — possess bar visible

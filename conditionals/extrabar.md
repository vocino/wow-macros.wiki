---
conditional: extrabar
syntax: "[extrabar]"
allowed_values: none
tests: UI (extra action button visibility)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `extrabar`

## What it tests

Whether the extra action button is visible. Evaluated against the UI, not any unit. Negate with `noextrabar`.

## Syntax

`[extrabar]` — no arguments.

## Examples

```text
/cast [extrabar] Extra Action 1
/stopmacro [noextrabar]
```

## What it cannot test

`extrabar` only reports extra-button visibility. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [overridebar](overridebar.md) — override bar replacing main bar
- [bonusbar](bonusbar.md) — bonus bar visible
- [actionbar](actionbar.md) — main bar page shown

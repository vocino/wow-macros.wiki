---
conditional: actionbar
syntax: "[actionbar:n] or [bar:n] or [bar:n1/n2/...]"
allowed_values: action-bar page number, or slash-separated list of page numbers
tests: UI (shown action-bar page)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `actionbar` (aliases `bar`)

## What it tests

Whether action-bar page `n` is currently shown (roughly `GetActionBarPage`), or any listed page with `[bar:n1/n2/...]`. `bar` is a shorthand alias. Evaluated against the UI, not any unit. Negate with `noactionbar` / `nobar`.

## Syntax

`[actionbar:n]`, `[bar:n]`, or `[bar:n1/n2/...]`.

## Examples

```text
/cast [bar:1] Spell A; [bar:2] Spell B
/changeactionbar [bar:1] 2
```

## What it cannot test

`actionbar` only reports which bar page is shown. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It does not read what is on the bar's buttons.

## Related conditionals

- [bonusbar](bonusbar.md) — bonus bar visible
- [overridebar](overridebar.md) — override bar replacing main bar
- [possessbar](possessbar.md) — possess bar visible
- [shapeshift](shapeshift.md) — temp shapeshift bar
- [extrabar](extrabar.md) — extra action button

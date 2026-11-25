---
conditional: form
syntax: "[form:n] (alias [stance:n])"
allowed_values: shapeshift form number per GetShapeshiftForm
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `form` (alias `stance`)

## What it tests

Whether you are in shapeshift form number `n` (per `GetShapeshiftForm`). Always evaluated against the player. Negate with `noform` / `nostance`. Exact `n` values are class- and form-dependent and live on the `GetShapeshiftForm` page, not the conditionals page.

## Syntax

`[form:n]` or `[stance:n]`.

## Examples

```text
/cast [form:1] Bash; [form:3] Mangle
/cast [nostance:1] Bear Form
```

## What it cannot test

`form` only reports shapeshift-form number. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [stealth](stealth.md) — stealth state
- [spec](spec.md) — active specialization
- [shapeshift](shapeshift.md) — temp shapeshift bar visible (UI state)

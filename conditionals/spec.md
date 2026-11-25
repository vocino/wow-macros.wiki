---
conditional: spec
syntax: "[spec:n] or [spec:n1/n2]"
allowed_values: specialization index, or slash-separated list of indices
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `spec`

## What it tests

Whether your active specialization is the nth spec (roughly `GetSpecialization`), or any of the listed specs with `[spec:n1/n2]`. Always evaluated against the player. Negate with `nospec`. Spec numbers are class-dependent.

## Syntax

`[spec:n]` or `[spec:n1/n2]` (e.g. `[spec:1/2]`).

## Examples

```text
/cast [spec:1] Devastate; [spec:2] Mortal Strike
/cast [spec:3] Bear Form
```

## What it cannot test

`spec` only reports active specialization. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It does not read talents within the spec (the old `talent:` conditional was removed in 10.0.0).

## Related conditionals

- [known](known.md) — spell known (works across specs)
- [talent](talent.md) — REMOVED in 10.0.0
- [form](form.md) — shapeshift form

---
conditional: cursor
syntax: "[cursor]"
allowed_values: none
tests: UI (dragging an action button)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `cursor`

## What it tests

Whether you are dragging an action button — an item, spell, or macro on the cursor (roughly `GetCursorInfo`). Evaluated against the UI, not any unit. Negate with `nocursor`.

NOTE: distinct from the `@cursor` target token (ground under the cursor). Same word, different syntax slot and meaning.

## Syntax

`[cursor]` — no arguments.

## Examples

```text
/use [nocursor] Some Item
/stopmacro [cursor]
```

## What it cannot test

`cursor` only reports button-drag state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. It says nothing about where the pointer is pointing.

## Related conditionals

- [button](button.md) — mouse button that triggered the click
- [modifier](modifier.md) — keyboard modifiers held

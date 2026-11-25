---
conditional: modifier
syntax: "[modifier] or [mod] or [mod:key] or [mod:action]"
allowed_values: shift, ctrl, alt, lshift, rshift, ... or any IsModifiedClick action title
tests: UI (keyboard modifiers / click actions held)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `modifier` (alias `mod`)

## What it tests

Whether a keyboard modifier is held: bare `[modifier]`/`[mod]` for any modifier, `[mod:key]` for a specific key (`shift`, `ctrl`, `alt`, `lshift`, `rshift`, ...), or `[mod:action]` for any `IsModifiedClick` action title. Evaluated against the UI, not any unit. Negate with `nomodifier` / `nomod`.

## Syntax

`[modifier]`, `[mod]`, `[mod:key]`, or `[mod:action]`. Exact action titles live on the linked `IsModifiedClick` page, not the conditionals page.

## Examples

```text
/cast [mod:shift] Spell A; Spell B
/cast [@player,mod:alt] Regrowth
/focus [@mouseover,mod:alt]
```

## What it cannot test

`modifier` only reports held keys/click-actions. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. Mouse buttons are `button`, not `modifier`.

## Related conditionals

- [button](button.md) — mouse button that triggered the click
- [cursor](cursor.md) — dragging an action button

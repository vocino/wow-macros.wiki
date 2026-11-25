---
conditional: button
syntax: "[button:n] or [btn:n] or [btn:n1/n2/...] or [btn:<virtual click>]"
allowed_values: mouse button number (1 left, 2 right, 3 middle, 4/5+ extra), list, or virtual click name
tests: UI (mouse button that triggered the click)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `button` (alias `btn`)

## What it tests

Which mouse button triggered the click (roughly `OnClick`): 1 = left, 2 = right, 3 = middle, 4/5+ = extra buttons — or a virtual click name. Evaluated against the UI, not any unit. `btn` is a shorthand alias; `btn:n1/n2/...` matches any listed button.

## Syntax

`[button:n]`, `[btn:n]`, `[btn:n1/n2/...]`, or `[btn:<virtual click>]`. Exact virtual-click names live on linked API pages, not the conditionals page.

## Examples

```text
/cast [btn:1] Spell A; [btn:2] Spell B
/use [btn:2] Healthstone
```

## What it cannot test

`button` only reports the triggering mouse button. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority. Keyboard modifiers are `modifier`, not `button`.

## Related conditionals

- [modifier](modifier.md) — shift/ctrl/alt or click-action held
- [cursor](cursor.md) — dragging an action button (different `cursor` slot)

---
conditional: talent
syntax: "[talent:...] (REMOVED)"
allowed_values: none (removed)
tests: none (removed in 10.0.0)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: added 6.0.2 (2014-10-14), removed 10.0.0 (2022-10-25)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `talent` (REMOVED)

## What it tests

Nothing — this conditional was REMOVED in patch 10.0.0. It was added in 6.0.2 and tested talent selection, but no longer exists. Do not use it; use `spec` or `known` instead.

## Syntax

Former syntax `[talent:...]`. No longer valid.

## Examples

```text
/cast [spec:1] Spec One Spell; Spec Two Spell
/cast [known:My Talent Spell] My Talent Spell; Fallback
```

## What it cannot test

As a removed keyword, `talent` tests nothing. Even when it existed it did not test cooldown, aura, health, mana/resource, or rotation. Current macros likewise cannot branch on cooldown, aura, health, mana/resource, or rotation priority.

## Related conditionals

- [spec](spec.md) — active specialization (current replacement)
- [known](known.md) — spell known (current replacement, added 10.0.2)

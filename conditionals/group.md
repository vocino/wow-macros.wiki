---
conditional: group
syntax: "[group] or [group:party] or [group:raid]"
allowed_values: party, raid (or bare, either)
tests: player only (always @player)
cannot_test: cooldown, aura, health, mana, resource, rotation
versions: unknown (page lineage 2.0.1-10.0.7)
patch_verified: 2026-11-25
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
  - https://wowpedia.fandom.com/wiki/Secure_command_options
---

# `group`

## What it tests

Whether *you* are grouped: bare `[group]` for any group, `[group:party]` for a party, `[group:raid]` for a raid (roughly `IsInGroup` / `IsInRaid`). Always evaluated against the player. Negate with `nogroup`.

Do not confuse with `party`/`raid`, which test whether the *target* is in your party/raid.

## Syntax

`[group]`, `[group:party]`, or `[group:raid]`.

## Examples

```text
/cast [group:raid] Mass Dispel; Dispel Magic
/invite FriendName [nogroup]
```

## What it cannot test

`group` only reports your grouped state. It cannot test cooldown, aura (buff/debuff), health, mana or any other resource, or rotation priority.

## Related conditionals

- [party](party.md) — target in your party (excludes self)
- [raid](raid.md) — target in your raid

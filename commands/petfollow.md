---
command: /petfollow
aliases: []
syntax: "/petfollow [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /petfollow

## What it does

Calls your pet back to follow you, cancelling its current attack. The recall command: movement plus disengage in one line.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/petfollow [conditions]
```

## Examples

```text
/petfollow
```

```text
/stopattack
/petpassive
/petfollow
/cast Polymorph
```

## Edge cases

- Follow cancels the attack. [/petstay](petstay.md) holds position without cancelling; [/petpassive](petpassive.md) changes willingness without moving. The full CC recall is mode + follow.
- After the danger passes, the pet needs an explicit re-send via [/petattack](petattack.md) or a mode that re-engages.
- Never blocked by the GCD; safe as a trailing line.

## Common mistakes

- Setting [/petpassive](petpassive.md) without `/petfollow` and watching the pet stand in the fire it was already fighting in.
- Expecting follow to also set Passive. It moves and disengages; the mode is unchanged, so an Assist pet re-engages on your next attack.
- Spamming it in a damage macro, yanking the pet off its target every press.

## Related commands

- [/petstay](petstay.md)
- [/petpassive](petpassive.md)
- [/petattack](petattack.md)
- [/petmoveto](petmoveto.md)

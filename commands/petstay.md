---
command: /petstay
aliases: []
syntax: "/petstay [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /petstay

## What it does

Orders your pet to hold its current location. The plant command: sentry at a door, parking out of patrol paths, holding a flank while you move.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/petstay [conditions]
```

## Examples

```text
/petstay
```

## Edge cases

- Stay holds position; it does not cancel attacks or change mode. A pet in combat stays in combat at that spot. Recall needs [/petfollow](petfollow.md); calming needs [/petpassive](petpassive.md).
- Persists until you move the pet again with follow, moveto, or attack orders.
- Combine with [/petmoveto](petmoveto.md) for exact placement: moveto for the spot, stay for the hold.

## Common mistakes

- Using stay as a recall. The pet stops where it is, which may be inside the fire.
- Expecting stay to stop the current fight. It holds ground; disengage separately.
- Forgetting a stayed pet behind after the pull moves on.

## Related commands

- [/petmoveto](petmoveto.md)
- [/petfollow](petfollow.md)
- [/petpassive](petpassive.md)
- [/petattack](petattack.md)

---
command: /petmoveto
aliases: []
syntax: "/petmoveto [conditions]"
args: "none (shows ground-target reticule; click a point)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /petmoveto

## What it does

Brings up the ground-targeting reticule; your pet moves to wherever you click. Precision positioning: park the pet on a ledge, out of fire, or on a flank.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/petmoveto [conditions]
```

## Examples

```text
/petmoveto
```

## Edge cases

- Two-step by nature: the line shows the reticule, and the click chooses the point. No click, no move.
- Movement only; engagement follows the pet's mode ([assist, defensive, passive](petassist.md)). Positioning and willingness stay independent.
- Cancel an unwanted reticule with [/stopspelltarget](stopspelltarget.md).

## Common mistakes

- Expecting the pet to move without the follow-up click.
- Expecting arrival to change the pet's mode. It moves under its current orders.
- Using it mid-chaos where [/petfollow](petfollow.md) (instant, no aim) was the right recall.

## Related commands

- [/petfollow](petfollow.md)
- [/petstay](petstay.md)
- [/stopspelltarget](stopspelltarget.md)
- [/petassist](petassist.md)

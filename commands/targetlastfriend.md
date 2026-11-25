---
command: /targetlastfriend
aliases: []
syntax: "/targetlastfriend [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetlastfriend

## What it does

Restores your last friendly target. The friendly-only counterpart to [/targetlasttarget](targetlasttarget.md): after healing or buffing one ally, snap back to the previous friendly without landing on an enemy.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/targetlastfriend [conditions]
```

## Examples

```text
/cast [@mouseover,help,nodead] Flash Heal
/targetlastfriend
```

## Edge cases

- Tracks friendlies only. If your last target was hostile, this does not return to it; that is [/targetlastenemy](targetlastenemy.md).
- No previous friendly means no-op.
- Useful in healer macros that dip to a mouseover and return to the tank.

## Common mistakes

- Expecting it to restore any previous target regardless of disposition. It restores friendlies only.
- Confusing it with [/targetfriend](targetfriend.md) cycling. This restores history; that cycles forward.

## Related commands

- [/targetlasttarget](targetlasttarget.md)
- [/targetlastenemy](targetlastenemy.md)
- [/targetfriend](targetfriend.md)

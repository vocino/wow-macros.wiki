---
command: /targetlastenemy
aliases: []
syntax: "/targetlastenemy [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetlastenemy

## What it does

Restores your last hostile target. The hostile-only counterpart to [/targetlasttarget](targetlasttarget.md): after a friendly dip (off-heal, dispel, buff), snap back to the enemy.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/targetlastenemy [conditions]
```

## Examples

```text
/cast [@mouseover,help,nodead] Cleanse
/targetlastenemy
```

## Edge cases

- Tracks hostiles only. Previous friendly targets are restored by [/targetlastfriend](targetlastfriend.md).
- No previous hostile means no-op.
- If the last enemy died meanwhile, combine with a `[nodead]`-gated cycler rather than landing on a corpse.

## Common mistakes

- Expecting it to restore any previous target. Hostiles only.
- Landing back on a dead mob. Follow with conditional re-targeting when the kill order moves fast.
- Confusing it with [/targetenemy](targetenemy.md) cycling. This restores history; that cycles forward.

## Related commands

- [/targetlasttarget](targetlasttarget.md)
- [/targetlastfriend](targetlastfriend.md)
- [/targetenemy](targetenemy.md)

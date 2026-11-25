---
command: /targetfriendplayer
aliases: []
syntax: "/targetfriendplayer [conditions] [1]"
args: "optional 1 to cycle in reverse"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetfriendplayer

## What it does

Cycles friendly players only, emulating CTRL-TAB restricted to players. A trailing `1` reverses direction.

Secure command: accepts conditionals, works in combat. May appear only ONCE per macro.

## Syntax

```text
/targetfriendplayer [conditions] [1]
```

## Examples

```text
/targetfriendplayer
/cast [help,nodead] Flash Heal
```

## Edge cases

- Skips friendly NPCs, which keeps healer cycling on actual group members in mixed crowds.
- Once-per-macro limit shared with all cyclers.
- For fixed group members, `[@party1]`-style conditionals or [/targetparty](targetparty.md) are more deterministic.

## Common mistakes

- Pairing it with another cycler in one macro. Only the first fires.
- Expecting it to skip the dead. Gate with `[nodead]`.
- Using it solo instead of mouseover/focus healing patterns, which are faster for triage.

## Related commands

- [/targetfriend](targetfriend.md)
- [/targetenemyplayer](targetenemyplayer.md)
- [/targetparty](targetparty.md)

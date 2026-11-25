---
command: /targetenemyplayer
aliases: []
syntax: "/targetenemyplayer [conditions] [1]"
args: "optional 1 to cycle in reverse"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetenemyplayer

## What it does

Cycles hostile players only, emulating TAB restricted to players. A trailing `1` reverses direction. The PvP counterpart to [/targetenemy](targetenemy.md).

Secure command: accepts conditionals, works in combat. May appear only ONCE per macro.

## Syntax

```text
/targetenemyplayer [conditions] [1]
```

## Examples

```text
/targetenemyplayer
/cast [harm,nodead] Counterspell
```

## Edge cases

- Players only: enemy NPCs and pets are skipped, which is the entire point in battlegrounds.
- Once-per-macro limit shared with all cyclers.
- In PvE zones with no hostile players nearby, it does nothing.

## Common mistakes

- Using it for PvE and concluding it is broken. It only sees hostile players.
- Doubling it with `/targetenemy` in one macro. Only the first cycler fires.
- Expecting it to prefer healers or flag carriers. It cycles mechanically.

## Related commands

- [/targetenemy](targetenemy.md)
- [/targetfriendplayer](targetfriendplayer.md)
- [/target](target.md)

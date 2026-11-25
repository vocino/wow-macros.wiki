---
command: /targetenemy
aliases: []
syntax: "/targetenemy [conditions] [1]"
args: "optional 1 to cycle in reverse"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetenemy

## What it does

Cycles to the nearest hostile unit, emulating the TAB key. A trailing `1` reverses direction. Each press advances one enemy.

Secure command: accepts conditionals, works in combat. May appear only ONCE per macro.

## Syntax

```text
/targetenemy [conditions] [1]
```

## Examples

```text
/targetenemy
/targetenemy [nodead] 1
/cleartarget [dead]
/targetenemy [nodead]
```

## Edge cases

- Once-per-macro limit: a second `/targetenemy` line in the same macro is ignored. The same limit covers `/targetfriend`, `/targetenemyplayer`, `/targetfriendplayer`, `/targetparty`, and `/targetraid`.
- Cycles hostiles only; friendlies need [/targetfriend](targetfriend.md), players-only needs [/targetenemyplayer](targetenemyplayer.md).
- Reverse (`1`) walks the cycle backwards, useful when TAB overshoots.

## Common mistakes

- Putting two cyclers in one macro and expecting double advancement. Only the first fires.
- Expecting it to skip CC'd or already-dead mobs. It cycles mechanically; gate with `[nodead]` where it matters.
- Confusing it with [/target](target.md) name matching. This cycles; it never takes a name.

## Related commands

- [/targetfriend](targetfriend.md)
- [/targetenemyplayer](targetenemyplayer.md)
- [/target](target.md)
- [/cleartarget](cleartarget.md)

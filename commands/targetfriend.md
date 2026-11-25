---
command: /targetfriend
aliases: []
syntax: "/targetfriend [conditions] [1]"
args: "optional 1 to cycle in reverse"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetfriend

## What it does

Cycles to the nearest friendly unit, emulating CTRL-TAB. A trailing `1` reverses direction. The healer's counterpart to [/targetenemy](targetenemy.md).

Secure command: accepts conditionals, works in combat. May appear only ONCE per macro.

## Syntax

```text
/targetfriend [conditions] [1]
```

## Examples

```text
/targetfriend
/targetfriend [nodead] 1
```

## Edge cases

- Once-per-macro limit shared with the other cyclers: only one cycling command fires per macro.
- Cycles friendlies only, including players and NPCs; players-only cycling is [/targetfriendplayer](targetfriendplayer.md), group members are [/targetparty](targetparty.md).
- Dead friendlies are cycled to mechanically unless gated with `[nodead]`.

## Common mistakes

- Stacking `/targetfriend` with another cycler in one macro. Only the first runs.
- Cycling past your intended heal target in a crowd. For a named ally, [/target](target.md) or `[@name]` conditionals are more precise.
- Expecting it to prefer players over NPCs. It does not discriminate.

## Related commands

- [/targetenemy](targetenemy.md)
- [/targetfriendplayer](targetfriendplayer.md)
- [/targetparty](targetparty.md)
- [/target](target.md)

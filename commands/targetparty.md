---
command: /targetparty
aliases: []
syntax: "/targetparty [conditions] [1]"
args: "optional 1 to cycle in reverse"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetparty

## What it does

Cycles the nearest party members one per press. A trailing `1` reverses direction. The five-man counterpart to [/targetraid](targetraid.md).

Secure command: accepts conditionals, works in combat. May appear only ONCE per macro.

## Syntax

```text
/targetparty [conditions] [1]
```

## Examples

```text
/targetparty
/cast [help,nodead] Renew
```

## Edge cases

- Party members only; outside a party it has nothing to cycle to.
- Once-per-macro limit shared with all cyclers.
- In raids, party cycling only walks your own five-man subgroup; use [/targetraid](targetraid.md) for the full roster.

## Common mistakes

- Expecting it to walk the whole raid. It walks your party subgroup.
- Combining it with another cycler in one macro.
- Cycling when a direct `[@partyN]` conditional would land first time.

## Related commands

- [/targetraid](targetraid.md)
- [/targetfriendplayer](targetfriendplayer.md)
- [/assist](assist.md)

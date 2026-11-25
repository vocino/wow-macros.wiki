---
command: /targetraid
aliases: []
syntax: "/targetraid [conditions] [1]"
args: "optional 1 to cycle in reverse"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetraid

## What it does

Cycles the nearest raid members one per press. A trailing `1` reverses direction. The raid-wide counterpart to [/targetparty](targetparty.md).

Secure command: accepts conditionals, works in combat. May appear only ONCE per macro.

## Syntax

```text
/targetraid [conditions] [1]
```

## Examples

```text
/targetraid
/cast [help,nodead] Flash Heal
```

## Edge cases

- Raid members only; outside a raid it has nothing to cycle to.
- Once-per-macro limit shared with all cyclers.
- Cycles by proximity, not by need. Emergency triage belongs to mouseover or focus patterns, not to proximity cycling.

## Common mistakes

- Using it in a party and getting nothing. Parties need [/targetparty](targetparty.md).
- Stacking it with another cycler in one macro.
- Expecting lowest-health-first behavior. Macros cannot read health; proximity order is all there is.

## Related commands

- [/targetparty](targetparty.md)
- [/targetfriendplayer](targetfriendplayer.md)
- [/assist](assist.md)

---
command: /targetlasttarget
aliases: []
syntax: "/targetlasttarget [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetlasttarget

## What it does

Restores your previous target, toggling back after a target switch. The standard "look back" step after spot-targeting an add or a CC assignment.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/targetlasttarget [conditions]
```

## Examples

```text
/cast [@focus,harm,nodead] Polymorph
/targetlasttarget
```

## Edge cases

- Restores the immediately previous target only. There is no deeper history; for last-friendly and last-hostile specifically, see [/targetlastfriend](targetlastfriend.md) and [/targetlastenemy](targetlastenemy.md).
- If there is no previous target, it does nothing.
- Pairs naturally with a conditional cast: CC the focus, then snap back to the boss.

## Common mistakes

- Expecting multi-step history. One level only.
- Using it where a stored [/focus](focus.md) would be more reliable across several switches.
- Calling it unconditionally after every cast and undoing deliberate target changes.

## Related commands

- [/targetlastfriend](targetlastfriend.md)
- [/targetlastenemy](targetlastenemy.md)
- [/focus](focus.md)
- [/target](target.md)

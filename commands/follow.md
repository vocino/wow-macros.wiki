---
command: /follow
aliases: []
syntax: "/follow"
args: "none (follows your current target)"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /follow

## What it does

Makes your character follow the currently selected target. Auto-run behind the leader, follow-the-rail multiboxing, and "stay on the tank" movement.

Only the one-line index description was inspected; argument details are unverified.

## Syntax

```text
/follow
```

## Examples

```text
/target PartyLeader
/follow
```

## Edge cases

- Follows your target. No target, no follow.
- Any movement input breaks follow; combat actions generally keep it until you move.
- Do not confuse with [/petfollow](petfollow.md), which recalls your pet to you. This moves you to your target.

## Common mistakes

- Calling it with no target and standing still.
- Expecting it to follow a name directly. Target first (see [/target](target.md) / [/assist](assist.md)), then follow.
- Mixing it up with [/petfollow](petfollow.md).

## Related commands

- [/target](target.md)
- [/assist](assist.md)
- [/petfollow](petfollow.md)

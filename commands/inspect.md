---
command: /inspect
aliases: []
syntax: "/inspect"
args: "none (inspects your current target)"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /inspect

## What it does

Opens the Inspection UI for the currently selected target, showing their gear and talents where the game permits.

Only the one-line index description was inspected; argument details are unverified.

## Syntax

```text
/inspect
```

## Examples

```text
/target TankName
/inspect
```

## Edge cases

- Needs a valid inspectable target in range. Distant, hostile-out-of-rules, or missing targets open nothing.
- Inspection is information display, not protected action; game rules (range, faction, privacy) still apply.

## Common mistakes

- Calling it with no target and seeing nothing happen.
- Expecting it to work on anything at any distance. Range and game rules apply.
- Confusing it with [/who](who.md) (player lookup) or the armory. This is the in-game inspect window.

## Related commands

- [/target](target.md)
- [/who](who.md)
- [/trade](trade.md)

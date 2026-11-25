---
command: /friend
aliases: []
syntax: "/friend <player name>"
args: "player name to add to Friends list"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /friend

## What it does

Adds the named player to your Friends list. Social-list management from a macro line; the removal counterpart is [/removefriend](removefriend.md).

Only the one-line index description was inspected; exact argument order is unverified.

## Syntax

```text
/friend <player name>
```

## Examples

```text
/friend ThrallFan
```

## Edge cases

- Social commands touch no protected state, so they run any time, including mid-combat.
- Names follow normal targeting/naming rules; cross-realm names need their usual suffix form.

## Common mistakes

- Expecting it to invite, whisper, or target the player. It only edits the Friends list.
- Mixing it up with [/ignore](ignore.md) (the block list) or [/removefriend](removefriend.md) (the undo).

## Related commands

- [/removefriend](removefriend.md)
- [/ignore](ignore.md)
- [/unignore](unignore.md)
- [/who](who.md)

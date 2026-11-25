---
command: /removefriend
aliases: []
syntax: "/removefriend <player name>"
args: "player name to remove from Friends list"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /removefriend

## What it does

Removes the named player from your Friends list. The undo of [/friend](friend.md).

Only the one-line index description was inspected; exact argument order is unverified.

## Syntax

```text
/removefriend <player name>
```

## Examples

```text
/removefriend OldBuddy
```

## Edge cases

- Social command: runs any time, touches no protected state.
- Removing someone who is not on the list is a silent no-op.

## Common mistakes

- Expecting it to also ignore the player. Friends and ignore are separate lists; removal here does not block whispers. See [/ignore](ignore.md).
- Confusing it with [/unignore](unignore.md), which edits the other list.

## Related commands

- [/friend](friend.md)
- [/ignore](ignore.md)
- [/unignore](unignore.md)

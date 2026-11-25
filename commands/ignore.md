---
command: /ignore
aliases: []
syntax: "/ignore <player name>"
args: "player name to add to ignore list"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /ignore

## What it does

Adds the named player to your ignore list, blocking their whispers and chat. The removal counterpart is [/unignore](unignore.md).

Only the one-line index description was inspected; exact argument order is unverified.

## Syntax

```text
/ignore <player name>
```

## Examples

```text
/ignore Spammy
```

## Edge cases

- Social command: no protected state, runs any time.
- Ignore is about chat visibility, not gameplay. It does not block duels, grouping, or enemy actions.

## Common mistakes

- Expecting it to block gameplay interaction. It blocks communication.
- Confusing it with [/friend](friend.md) (friends list) or [/unignore](unignore.md) (the undo).

## Related commands

- [/unignore](unignore.md)
- [/friend](friend.md)
- [/removefriend](removefriend.md)

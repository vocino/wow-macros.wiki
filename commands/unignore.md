---
command: /unignore
aliases: []
syntax: "/unignore <player name>"
args: "player name to remove from ignore list"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /unignore

## What it does

Removes the named player from your ignore list, restoring their chat. The undo of [/ignore](ignore.md).

Only the one-line index description was inspected; exact argument order is unverified.

## Syntax

```text
/unignore <player name>
```

## Examples

```text
/unignore ReformedSpammer
```

## Edge cases

- Social command: runs any time.
- Unignoring someone never on the list is a silent no-op.

## Common mistakes

- Expecting it to add them as a friend. It only lifts the block; friendship is [/friend](friend.md).
- Confusing it with [/removefriend](removefriend.md), which edits the other list.

## Related commands

- [/ignore](ignore.md)
- [/friend](friend.md)
- [/removefriend](removefriend.md)

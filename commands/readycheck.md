---
command: /readycheck
aliases: []
syntax: "/readycheck"
args: "none"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /readycheck

## What it does

Performs a ready check for the party or raid.

## Syntax

```text
/readycheck
```

## Examples

```text
/readycheck
```

## Edge cases

- Only the one-line index description on the Macro_commands page was inspected for this command. Exact argument order and restrictions are unverified; confirm in game.
- Non-secure group command: it does not accept conditions in brackets. Loot-rule changes may be refused by game rules at some moments; that refusal comes from the game, not the macro.

## Common mistakes

- Putting bracket conditions on it. Only secure commands accept conditionals.
- Expecting it to override party or raid leadership rules. Permissions and game rules still apply.

## Related commands

- /promote, /rw


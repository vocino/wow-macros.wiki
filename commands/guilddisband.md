---
command: /guilddisband
aliases: []
syntax: "/guilddisband"
args: "none documented"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /guilddisband

## What it does

Disbands the guild. Requires guild leadership; irreversible in game.

## Syntax

```text
/guilddisband
```

## Examples

```text
/guilddisband
```

## Edge cases

- Only the one-line index description on the Macro_commands page was inspected for this command. Exact argument order and restrictions are unverified; confirm in game.
- Non-secure guild command: it does not accept conditions in brackets. Guild management follows game permission rules (rank and privileges).

## Common mistakes

- Putting bracket conditions on it. Only secure commands accept conditionals.
- Expecting it to work without the guild rank or privileges the action requires. Permission errors come from the game, not the macro.

## Related commands

- /guildquit, /guildleader


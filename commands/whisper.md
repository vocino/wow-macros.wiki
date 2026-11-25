---
command: /whisper
aliases: [/tell]
syntax: "/whisper <player> <message>"
args: "player name and message text"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /whisper

## What it does

Sends a private whisper to a player. /tell is an alias.

## Syntax

```text
/whisper <player> <message>
```

## Examples

```text
/whisper ThrallFan hello
```

## Edge cases

- Only the one-line index description on the Macro_commands page was inspected for this command. Exact argument order, ranges, and restrictions are unverified; confirm in game.
- Non-secure command: it does not accept conditions in brackets and touches no protected state, so it runs any time its game rules allow.

## Common mistakes

- Putting bracket conditions on it. Only secure commands accept conditionals; chat and social commands do not.
- Expecting cast-style feedback or sequencing rules to apply. Those belong to the secure cast family and #show.

## Related commands

- /reply, /emote, /ignore


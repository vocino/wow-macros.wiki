---
command: /emote
aliases: []
syntax: "/emote <text>"
args: "emote text"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /emote

## What it does

Performs an emote with the given text. Emote slash commands such as /dance or /bow (about 200 total) are also usable as macro lines, combinable with /say and /cast.

## Syntax

```text
/emote <text>
```

## Examples

```text
/emote charges forward!
```

## Edge cases

- Only the one-line index description on the Macro_commands page was inspected for this command. Exact argument order, ranges, and restrictions are unverified; confirm in game.
- Non-secure command: it does not accept conditions in brackets and touches no protected state, so it runs any time its game rules allow.

## Common mistakes

- Putting bracket conditions on it. Only secure commands accept conditionals; chat and social commands do not.
- Expecting cast-style feedback or sequencing rules to apply. Those belong to the secure cast family and #show.

## Related commands

- /say, /yell


---
command: /unmoderator
aliases: []
syntax: "/unmoderator"
args: "channel and user, order unverified"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /unmoderator

## What it does

Removes moderation rights from a user in a user-created channel.

## Syntax

```text
/unmoderator
```

## Examples

```text
/unmoderator
```

## Edge cases

- Only the one-line index description on the Macro_commands page was inspected for this command. Exact argument order, ranges, and restrictions are unverified; confirm in game.
- Non-secure command: it does not accept conditions in brackets and touches no protected state, so it runs any time its game rules allow.

## Common mistakes

- Putting bracket conditions on it. Only secure commands accept conditionals; chat and social commands do not.
- Expecting cast-style feedback or sequencing rules to apply. Those belong to the secure cast family and #show.

## Related commands

- /moderator, /mute


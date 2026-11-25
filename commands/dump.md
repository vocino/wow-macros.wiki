---
command: /dump
aliases: []
syntax: "/dump <variable>"
args: "variable name"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /dump

## What it does

Displays the value of a variable for debugging.

## Syntax

```text
/dump <variable>
```

## Examples

```text
/dump
```

## Edge cases

- Only the one-line index description on the Macro_commands page was inspected for this command. Exact arguments and output format are unverified; confirm in game.
- Insecure, read-only devtool: it inspects client state and returns nothing to the macro. It cannot gate or drive later lines.

## Common mistakes

- Putting bracket conditions on it. Only secure commands accept conditionals.
- Expecting its output to feed macro logic. Macros cannot read devtool output; branching needs secure conditionals on cast lines.

## Related commands

- /api, /script


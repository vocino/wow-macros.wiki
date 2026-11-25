---
command: /logout
aliases: []
syntax: "/logout"
args: "none"
secure: false
works_in_combat: unknown
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /logout

## What it does

Logs out to the character select screen.

## Syntax

```text
/logout
```

## Examples

```text
/logout
```

## Edge cases

- Only the one-line index description on the Macro_commands page was inspected for this command. Exact arguments and side effects are unverified; confirm in game.
- Non-secure system command: it does not accept conditions in brackets. Several system commands carry tainted or CVar side effects and must never be treated as macro logic.

## Common mistakes

- Putting bracket conditions on it. Only secure commands accept conditionals.
- Using it mid-macro as if it returned a value or gated later lines. System commands perform their action and return nothing to the macro.

## Related commands

- /quit, /reload


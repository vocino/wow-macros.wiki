---
command: /enableaddons
aliases: []
syntax: "/enableaddons"
args: "none documented"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /enableaddons

## What it does

Enables all addons and reloads the UI.

## Syntax

```text
/enableaddons
```

## Examples

```text
/enableaddons
```

## Edge cases

- Only the one-line index description on the Macro_commands page was inspected for this command. Exact arguments and side effects are unverified; confirm in game.
- Non-secure system command: it does not accept conditions in brackets. Several system commands carry tainted or CVar side effects and must never be treated as macro logic.

## Common mistakes

- Putting bracket conditions on it. Only secure commands accept conditionals.
- Using it mid-macro as if it returned a value or gated later lines. System commands perform their action and return nothing to the macro.

## Related commands

- /disableaddons, /reload


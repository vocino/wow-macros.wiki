---
command: /usetalents
aliases: []
syntax: "/usetalents"
args: "none"
secure: false
works_in_combat: no
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /usetalents

## What it does

Nothing. The dual-spec switch command is recognized by the parser but disabled: no action is performed. Only the one-line index description was inspected; the exact patch that disabled it was not verified.

## Syntax

```text
/usetalents
```

## Examples

```text
/usetalents
```

(Parses, does nothing. Switch specs through the UI.)

## Edge cases

- Silent no-op: the rest of the macro continues normally.
- Its presence in command lists is historical. Do not build spec-swap automation around it.

## Common mistakes

- Expecting a talent or spec change. None happens.
- Leaving it in copied macros as if it arms a conditional branch. It performs no test and returns no state.
- Confusing the dead command with the live `[spec:]` conditional, which does test your active specialization on modern clients.

## Related commands

- [/cast](cast.md)
- [/stopmacro](stopmacro.md)

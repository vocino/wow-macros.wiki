---
command: /random
aliases: []
syntax: "/random [X] [Y]"
args: "optional upper bound X, optional range X-Y"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /random

## What it does

Rolls dice in chat: bare `/random` rolls 1-100, `/random X` rolls 1-X, and `/random X Y` rolls X-Y. Loot rolls, mount decisions, and any group dispute resolution.

Only the one-line index description was inspected. Non-secure chat command; works anywhere chat works.

## Syntax

```text
/random [X] [Y]
```

## Examples

```text
/random
/random 6
/random 1 100
```

## Edge cases

- Output goes to chat/roll channels, not into macro state. A macro cannot read its own roll; there is no branching on the result.
- Two-number form is a range, not two dice. `/random 1 100` matches the default roll.

## Common mistakes

- Expecting the macro to capture the roll and branch on it. Macros cannot read chat output or random results.
- Confusing `/random` (dice) with [/randompet](randompet.md) (companion pet). Unrelated commands sharing a prefix.

## Related commands

- [/randompet](randompet.md)
- [/say](say.md)
- [/raid](raid.md)

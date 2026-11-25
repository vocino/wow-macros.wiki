---
command: /trade
aliases: []
syntax: "/trade"
args: "none (trades with your current target)"
secure: false
works_in_combat: no
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /trade

## What it does

Opens a trade window with your current target. Standard "target, then trade" macro tail.

Only the one-line index description was inspected; combat behavior is unverified, so assume game rules (proximity, willingness, combat restrictions) apply and test in game.

## Syntax

```text
/trade
```

## Examples

```text
/target TradePartner
/trade
```

## Edge cases

- Requires a cooperative nearby player target. No target or an unwilling/ineligible target means no window.
- Trading is a social UI action, not a protected combat action; normal trade rules (distance, faction, restrictions) govern.

## Common mistakes

- Opening trade with the wrong target because the [/target](target.md) line prefix-matched someone else.
- Expecting it to force a trade. Both sides still confirm.
- Using it mid-combat and hitting game-rule refusals.

## Related commands

- [/target](target.md)
- [/inspect](inspect.md)
- [/follow](follow.md)

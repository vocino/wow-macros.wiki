---
command: /cancelaura
aliases: []
syntax: "/cancelaura [conditions] <aura name>"
args: "name of a buff/aura on you to cancel"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /cancelaura

## What it does

Cancels (turns off) a named buff or aura on your own character. The classic use is dropping a temporary effect so it can be reapplied or replaced, for example cancelling a self-buff to recast it fresh.

Secure command: accepts conditionals and works in combat.

## Syntax

```text
/cancelaura [conditions] <aura name>
```

## Examples

```text
/cancelaura Horn of Winter
/cancelaura [stance:3] Defensive Stance
```

(The Horn of Winter pattern is the documented example: cancel the buff so the recast on the next line applies cleanly.)

## Edge cases

- Only affects auras on you. It cannot strip buffs from other players or debuffs from enemies.
- Exact name match; a wrong or partial name silently does nothing.
- Runs through the secure path, so it is safe to pair with [/cast](cast.md) lines in combat macros.

## Common mistakes

- Trying to cancel someone else's buff or an enemy debuff. It only cancels your own auras.
- Misspelling the aura name and assuming the command is broken.
- Expecting it to work on passive or permanent effects that cannot be right-click-cancelled. If you cannot click it off, `/cancelaura` cannot remove it either.

## Related commands

- [/cancelform](cancelform.md)
- [/cast](cast.md)
- [/stopcasting](stopcasting.md)

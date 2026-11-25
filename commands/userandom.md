---
command: /userandom
aliases: []
syntax: "/userandom [conditions] <spell-or-item-1, spell-or-item-2, ...>"
args: "comma-separated list of spells/items, one picked at random per press"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /userandom

## What it does

Uses one randomly picked entry from a comma-separated list of items or spells per keypress. The `/use` counterpart to [/castrandom](castrandom.md), including its currency caveat.

> Currency flag (2026-11-25): believed removed from the game in the Cataclysm era, but still listed on the `Macro_commands` index. No removal source was inspected. Verify in game before relying on it.

## Syntax

```text
/userandom [conditions] <spell-or-item-1, spell-or-item-2, ...>
```

## Examples

```text
/userandom Super Healing Potion, Super Mana Potion
/userandom [combat] Blood Fury, Berserking
```

## Edge cases

- Name conflicts resolve toward items, matching [/use](use.md).
- GCD and per-press rules match [/use](use.md): one GCD effect per press, failed attempt blocks later lines.
- Conditions apply to the whole line.

## Common mistakes

- Assuming it exists on a current Retail client. Test first; the safe modern fallback is explicit [/use](use.md) lines with `;` fallbacks.
- Expecting per-entry conditions or "use whichever is ready". Readiness is not testable from macros.

## Related commands

- [/castrandom](castrandom.md)
- [/use](use.md)
- [/castsequence](castsequence.md)

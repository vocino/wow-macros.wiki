---
command: "#show"
aliases: []
syntax: "#show <spell | item | itemID | invSlotID | bagID slot> [conditions]"
args: "what to display: spell, item, ID, inventory slot, or bag slot"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# #show

## What it does

Sets the macro's action-bar icon, cooldown sweep, and range indicator from the named spell or item, including conditional variants. Display-only metacommand: it changes feedback, never behavior. Always safe, including in combat.

Must be written lowercase (`#show`, not `#Show`). Cannot be combined with [#showtooltip](showtooltip.md): the two are mutually exclusive and the second is ignored.

## Syntax

```text
#show <spell | item | itemID | invSlotID | bagID slot> [conditions]
```

Place it on the first line of the macro. Accepts conditionals, so the shown icon can follow the same branches as the body.

## Examples

```text
#show Fireball
#show [mod:shift] Frost Nova; Blink
#show 13
```

## Edge cases

- A bare `#show` with no argument shows the feedback of whatever the macro body resolves to on that press.
- Item links, numeric IDs, inventory slots (13/14 for trinkets), and bag-slot pairs are all accepted.
- Because it is display-only, `#show` never causes taint and never fails in combat.

## Common mistakes

- Capitalizing it (`#Show` does nothing; lowercase is required).
- Combining `#show` and `#showtooltip` in one macro and expecting both. Only the first takes effect.
- Expecting `#show` to change what the macro casts. It only changes the icon, cooldown, and range dot.

## Related commands

- [#showtooltip](showtooltip.md)
- [/cast](cast.md)
- [/use](use.md)

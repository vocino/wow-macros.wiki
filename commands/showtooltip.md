---
command: "#showtooltip"
aliases: []
syntax: "#showtooltip [spell] [conditions]"
args: "optional spell whose tooltip (and icon feedback) to display"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# #showtooltip

## What it does

Overrides the tooltip shown for the macro button, and supplies icon/cooldown/range feedback like [#show](show.md). With no argument, shows the tooltip of whatever feedback the macro body resolves to. Display-only metacommand: always safe, including in combat.

Must be lowercase (`#showtooltip`). Cannot be combined with `#show`: the two are mutually exclusive and the second is ignored.

## Syntax

```text
#showtooltip [spell] [conditions]
```

Place it on the first line of the macro.

## Examples

```text
#showtooltip
#showtooltip Polymorph
#showtooltip [mod:shift,@focus,help,nodead] Polymorph; Polymorph
```

## Edge cases

- Bare `#showtooltip` follows the macro body's first-match resolution, so icon and tooltip stay in sync with conditional branches automatically.
- Works with the `[known:...]` conditional family (added 10.0.2) to reflect talent-dependent spells.
- Never causes taint; never blocked in combat.

## Common mistakes

- Capitalizing it or combining it with `#show`.
- Expecting it to alter targeting or casting. Like `#show`, it is feedback only.
- Writing a spell name that does not exactly match and getting a blank tooltip.

## Related commands

- [#show](show.md)
- [/cast](cast.md)
- [/use](use.md)

---
command: /targetexact
aliases: []
syntax: "/targetexact [conditions] <exact name>"
args: "exact unit name (no prefix matching)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /targetexact

## What it does

Targets a unit only on an exact full-name match. The precision sibling of [/target](target.md): no prefix guessing, so similarly named nearby units can never steal the match. If nothing matches exactly, your target is unchanged.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/targetexact [conditions] <exact name>
```

## Examples

```text
/targetexact Gamon
/targetexact [harm,nodead] Onyxia
```

## Edge cases

- Exact means exact, including any special characters in the name. A near-miss leaves your target untouched rather than picking second-best.
- Same ~90-yard area of interest as [/target](target.md).
- Preferred over `/target` for bosses and scripted mobs where a wrong prefix match would pull or break something.

## Common mistakes

- Typing a partial name out of `/target` habit and getting no target change at all.
- Expecting realm suffixes or titles to be optional. When in doubt, copy the name exactly as displayed.
- Using it for fast trash targeting where prefix `/target` plus cyclers would be quicker.

## Related commands

- [/target](target.md)
- [/targetenemy](targetenemy.md)
- [/cleartarget](cleartarget.md)

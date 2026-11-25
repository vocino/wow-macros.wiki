---
command: /usetoy
aliases: []
syntax: "/usetoy [conditions] <toy name>"
args: "toy name from the Toy Box"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /usetoy

## What it does

Uses a toy from the Toy Box by name. Cosmetic and fun effects without consuming bag space or macro `/use` item-matching subtleties.

Secure command: accepts conditionals. Only the one-line index description was inspected; behavior beyond that is unverified, including which toys are usable in combat (many toys are blocked in combat by game rules).

## Syntax

```text
/usetoy [conditions] <toy name>
```

## Examples

```text
/usetoy Train Set
/usetoy [nomod] Foam Sword
```

## Edge cases

- The toy must be collected in the Toy Box; uncollected names do nothing.
- Combat usability is per-toy game rules, not macro rules. A correctly written line can still fizzle mid-fight.
- Exact name match; partial names silently do nothing.

## Common mistakes

- Expecting every toy to work in combat or in instances. Many are restricted by zone or combat state.
- Misspelling the toy name.
- Using [/use](use.md) with a toy name when `/usetoy` is the direct path.

## Related commands

- [/use](use.md)
- [/cast](cast.md)
- [/dismount](dismount.md)

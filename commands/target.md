---
command: /target
aliases: [/tar]
syntax: "/target [conditions] <unitId | name prefix>"
args: "unit ID or nearest-match name prefix"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/MACRO_target
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /target

## What it does

Targets a unit by ID or by nearest prefix match on its name within roughly 90 yards (longer in battlegrounds). Accepts conditionals. The value part of secure options is ignored; only the conditional target matters.

`/tar` is an alias with identical behavior.

## Syntax

```text
/target [conditions] <unitId | name prefix>
```

## Examples

```text
/target Gamon
/target [@focus,help][] player
/target [nodead,harm] Onyxia
```

Prefix matching means `/target Gar` can select "Gamon" if it is the nearest match in the area of interest, including units you did not mean. See [/targetexact](targetexact.md) for exact-only matching.

## Edge cases

- Prefix, not exact: nearest unit whose name starts with the text wins. Irrelevant nearby units with similar prefixes can steal the match.
- `/targetenemy`, `/targetfriend`, and the party/raid cyclers may each appear only once per macro and are usually better for cycling; `/target` is for naming.
- Area of interest is about 90 yards outside battlegrounds; matches beyond that are not considered.

## Common mistakes

- Relying on a short prefix in a crowded area and targeting the wrong mob.
- Expecting `/target` to filter by hostility or health. It cannot; `harm`/`help`/`dead` conditionals gate whether it fires, not whom it picks beyond the name.
- Using `/target` where [/targetexact](targetexact.md) or a cycler was the right tool.

## Related commands

- [/targetexact](targetexact.md)
- [/targetenemy](targetenemy.md)
- [/targetfriend](targetfriend.md)
- [/cleartarget](cleartarget.md)
- [/assist](assist.md)
- [/focus](focus.md)

---
command: /petpassive
aliases: []
syntax: "/petpassive [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /petpassive

## What it does

Sets your pet to Passive mode: it never engages on its own and breaks off only on command. The safe mode for crowd control, skipping packs, and pet-management macros.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/petpassive [conditions]
```

## Examples

```text
/petpassive
/petfollow
```

```text
/stopattack
/petpassive
/cast Polymorph
```

## Edge cases

- Passive does not recall the pet; a pet already in melee stays in melee until [/petfollow](petfollow.md) or [/petstay](petstay.md) moves it. Mode and recall are separate steps, and the CC macro above needs both halves.
- Explicit [/petattack](petattack.md) still sends a passive pet for one engagement; the mode governs initiative, not obedience.
- Persists until another mode replaces it.

## Common mistakes

- Setting Passive and assuming the pet came back. It stopped volunteering; it did not move. Add `/petfollow`.
- Expecting Passive to stop an attack already ordered. Recall separately.
- Leaving the pet passive for the rest of the dungeon and losing its damage. Pair CC-mode lines with a re-engage line.

## Related commands

- [/petassist](petassist.md)
- [/petdefensive](petdefensive.md)
- [/petfollow](petfollow.md)
- [/petstay](petstay.md)
- [/petattack](petattack.md)

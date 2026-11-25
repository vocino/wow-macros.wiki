---
command: /summonpet
aliases: []
syntax: "/summonpet [conditions] <battle pet name>"
args: "battle (companion) pet name"
secure: false
works_in_combat: no
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /summonpet

## What it does

Summons a companion battle pet by name. Cosmetic pet management, distinct from the combat-pet family ([/petattack](petattack.md) and friends).

Only the one-line index description was inspected; conditional support, secure classification, and combat behavior are unverified. Battle-pet summoning is cosmetic UI state, so treat combat use as game-rules-dependent and test in game.

## Syntax

```text
/summonpet <battle pet name>
```

## Examples

```text
/summonpet Worg Pup
```

## Edge cases

- Companion pets only. Combat pets are class abilities, not `/summonpet` names.
- Must be a pet you own; unknown names silently do nothing.
- See [/dismisspet](dismisspet.md) (dismiss), [/randomfavoritepet](randomfavoritepet.md) (random favorite), and [/randompet](randompet.md) (random companion).

## Common mistakes

- Mixing up `/summonpet` (battle pet) with combat-pet summoning.
- Misspelling the pet name and getting silence.
- Expecting it to behave like [/petattack](petattack.md). Separate pet systems, separate commands.

## Related commands

- [/dismisspet](dismisspet.md)
- [/randomfavoritepet](randomfavoritepet.md)
- [/randompet](randompet.md)
- [/petdismiss](petdismiss.md)

---
command: /randompet
aliases: []
syntax: "/randompet"
args: "none (draws from your whole pet collection)"
secure: false
works_in_combat: no
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /randompet

## What it does

Summons a random non-combat companion pet from your collection. The uncurated counterpart to [/randomfavoritepet](randomfavoritepet.md).

Only the one-line index description was inspected; details beyond that are unverified.

## Syntax

```text
/randompet
```

## Examples

```text
/randompet
```

## Edge cases

- Draws from the whole collection, not favorites. For a curated draw, use [/randomfavoritepet](randomfavoritepet.md).
- Cosmetic only; never summons combat pets.

## Common mistakes

- Expecting a favorite. The full-collection draw is the point of this command; favorites-only is [/randomfavoritepet](randomfavoritepet.md).
- Confusing companion pets with combat pets. This never affects hunters, warlocks, or similar classes' active pets.

## Related commands

- [/randomfavoritepet](randomfavoritepet.md)
- [/summonpet](summonpet.md)
- [/dismisspet](dismisspet.md)

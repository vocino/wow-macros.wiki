---
command: /randomfavoritepet
aliases: []
syntax: "/randomfavoritepet"
args: "none (uses your favorites list)"
secure: false
works_in_combat: no
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /randomfavoritepet

## What it does

Summons a random pet from your favorited battle pets. The curated counterpart to [/randompet](randompet.md), which draws from the whole collection.

Only the one-line index description was inspected; details beyond that are unverified.

## Syntax

```text
/randomfavoritepet
```

## Examples

```text
/randomfavoritepet
```

## Edge cases

- Draws from favorites only. An empty favorites list means nothing to summon; curate the list first.
- Cosmetic only; never a combat action.

## Common mistakes

- Expecting it to use the full collection. Favorites only; the full-collection draw is [/randompet](randompet.md).
- Forgetting favorites are per-account UI state, so a fresh setup summons nothing until favorites exist.

## Related commands

- [/randompet](randompet.md)
- [/summonpet](summonpet.md)
- [/dismisspet](dismisspet.md)

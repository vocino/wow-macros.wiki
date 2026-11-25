---
command: /dismisspet
aliases: []
syntax: "/dismisspet [conditions]"
args: "none (conditions only)"
secure: false
works_in_combat: no
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /dismisspet

## What it does

Dismisses your active companion battle pet. The dismissal counterpart to [/summonpet](summonpet.md).

Only the one-line index description was inspected; details beyond that are unverified.

## Syntax

```text
/dismisspet
```

## Examples

```text
/dismisspet
```

## Edge cases

- Battle pets only. Combat pets are dismissed with [/petdismiss](petdismiss.md).
- No pet out means silent no-op.

## Common mistakes

- Mixing up `/dismisspet` (battle pet) with [/petdismiss](petdismiss.md) (combat pet).
- Expecting it to stable or unsummon a hunter/warlock pet. Wrong system.

## Related commands

- [/summonpet](summonpet.md)
- [/randomfavoritepet](randomfavoritepet.md)
- [/petdismiss](petdismiss.md)

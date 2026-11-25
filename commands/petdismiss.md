---
command: /petdismiss
aliases: []
syntax: "/petdismiss [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /petdismiss

## What it does

Dismisses your active combat pet. Used before mounting through tight spaces, before stealth skips, and in "solo mode" toggles.

Insecure-vs-secure note: dismissal is a protected pet action run through the secure path, so it is macro-safe; combat re-summoning follows normal game rules.

## Syntax

```text
/petdismiss [conditions]
```

Only the one-line index description was inspected; argument details beyond the bare command are unverified.

## Examples

```text
/petdismiss [mod:shift]
```

## Edge cases

- Dismissing with no pet out is a silent no-op.
- Do not confuse with battle-pet commands: [/dismisspet](dismisspet.md) is the companion-pet equivalent, and `/petdismiss` is the combat-pet one.
- Re-summoning mid-combat follows class and game rules, not macro rules.

## Common mistakes

- Mixing up `/petdismiss` (combat pet) with [/dismisspet](dismisspet.md) (battle pet).
- Dismissing before a jump that needs the pet's utility (bloodlust, battle rez) on landing.
- Expecting dismissal to be instant under all conditions; game rules apply.

## Related commands

- [/dismisspet](dismisspet.md)
- [/petfollow](petfollow.md)
- [/summonpet](summonpet.md)

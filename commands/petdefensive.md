---
command: /petdefensive
aliases: []
syntax: "/petdefensive [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /petdefensive

## What it does

Sets your pet to Defensive mode: it attacks what attacks you or it, and otherwise holds. Middle ground between [/petassist](petassist.md) (mirrors your aggression) and [/petpassive](petpassive.md) (never engages).

Secure command: accepts conditionals, works in combat. Only the one-line index description was inspected.

## Syntax

```text
/petdefensive [conditions]
```

## Examples

```text
/petdefensive
```

## Edge cases

- Defensive pets retaliate against attackers, which can break CC if the controlled mob taps the pet. Know the tradeoff in dungeons.
- Setting any reaction mode replaces the previous one.
- Recall is still [/petfollow](petfollow.md); mode and position are independent controls.

## Common mistakes

- Running Defensive in CC-heavy pulls and blaming the tank when the pet joins in.
- Expecting mode changes to move the pet. Mode is willingness to engage; position is [/petstay](petstay.md) / `/petfollow`.
- Confusing it with [/petassist](petassist.md). Assist keys off your attacks; Defensive keys off incoming attacks.

## Related commands

- [/petassist](petassist.md)
- [/petpassive](petpassive.md)
- [/petfollow](petfollow.md)
- [/petstay](petstay.md)

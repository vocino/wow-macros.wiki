---
command: /stopattack
aliases: []
syntax: "/stopattack [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /stopattack

## What it does

Stops auto-attack. Used in crowd-control, kiting, and "do not break it" macros where continuing to swing would break polymorph, sap, or a carefully held position.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/stopattack [conditions]
```

## Examples

```text
/stopattack
/cast Polymorph
```

```text
/stopattack [harm]
/cast [harm] Banish
```

## Edge cases

- Stops white swings only. Your pet keeps attacking unless told otherwise; see [/petfollow](petfollow.md), which cancels the pet's attack.
- Safe to pair with the cast on the next line: the attack stops first, then the CC lands.
- Like [/stopcasting](stopcasting.md), it never blocks later lines.

## Common mistakes

- Expecting it to recall your pet. Pet control is a separate command family.
- Using it in a damage macro where [/startattack](startattack.md) belongs, losing white damage after every press.
- Confusing it with [/stopcasting](stopcasting.md) (stops your spell) or [/stopspelltarget](stopspelltarget.md) (cancels the targeting reticule).

## Related commands

- [/startattack](startattack.md)
- [/petfollow](petfollow.md)
- [/stopcasting](stopcasting.md)
- [/cast](cast.md)

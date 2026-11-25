---
command: /startattack
aliases: []
syntax: "/startattack [conditions] [unit]"
args: "optional unit (defaults to your target)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /startattack

## What it does

Starts auto-attack against a unit, defaulting to your current target. The key unit for the optional argument is `target`, so `/startattack` with no argument attacks your target. Commonly placed after opener spells so melee swings begin even if the spell line is still resolving.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/startattack [conditions] [unit]
```

## Examples

```text
/cast Sinister Strike
/startattack
```

```text
/startattack [@focus,harm,nodead]
```

## Edge cases

- Without a unit argument it uses your target; with one, it uses the key unit `target` semantics (for example focus-target lines need the conditional form).
- Harmless to spam: starting an attack that is already running is a no-op, so trailing `/startattack` lines are safe in every offensive macro.
- Does not trigger the GCD and never blocks later lines.

## Common mistakes

- Omitting it from melee openers and standing in range doing nothing after a missed or resisted special.
- Confusing it with [/petattack](petattack.md) (sends your pet) or [/startattack]'s counterpart [/stopattack](stopattack.md).
- Passing a unit the macro cannot see. Unresolvable units leave the command inert.

## Related commands

- [/stopattack](stopattack.md)
- [/petattack](petattack.md)
- [/assist](assist.md)
- [/target](target.md)

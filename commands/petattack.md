---
command: /petattack
aliases: []
syntax: "/petattack [conditions] [unit]"
args: "optional unit (defaults to your target; key unit is pettarget)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /petattack

## What it does

Sends your pet to attack a unit, defaulting to your current target. The key unit for the argument is `pettarget`. The standard way to keep pet damage on the right mob without switching the pet to aggressive.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/petattack [conditions] [unit]
```

## Examples

```text
/petattack
/petattack [@focus,harm,nodead]
/cast Hunter's Mark
/petattack
```

## Edge cases

- Bare `/petattack` uses your target. Conditional targets like `[@focus]` or `[@mouseover]` redirect it for that press only.
- The pet keeps attacking until recalled. [/petfollow](petfollow.md) both follows and cancels the attack; [/petstay](petstay.md) holds position; [/petpassive](petpassive.md) changes reaction mode.
- Never blocked by the GCD; safe as a trailing line in damage macros.

## Common mistakes

- Expecting the pet to switch targets automatically when you do. It does not; each press sends it once.
- Forgetting to recall with `/petfollow` before crowd control, letting the pet break your own sheep or trap.
- Confusing it with [/startattack](startattack.md) (your own auto-attack).

## Related commands

- [/petfollow](petfollow.md)
- [/petstay](petstay.md)
- [/petpassive](petpassive.md)
- [/petdefensive](petdefensive.md)
- [/startattack](startattack.md)

---
command: /assist
aliases: []
syntax: "/assist [conditions] [name | unit]"
args: "optional player name or unit (defaults to target's target)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /assist

## What it does

Targets the target of the named entity, or of your current target when no argument is given. The standard "hit what the tank is hitting" command for group play.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/assist [conditions] [name | unit]
```

## Examples

```text
/assist
/assist TankName
/assist [@focus,help,nodead]
/cast [harm] Shoot
```

## Edge cases

- Bare `/assist` reads your target's target. If your target has no target, nothing happens.
- Named form assists a specific player regardless of your target, which is why raid assists name the main assist.
- Assist-then-cast pairs are one press each for the assist; the cast line that follows uses the newly acquired target on the same press.

## Common mistakes

- Assisting a dead or target-less unit and casting into no-target.
- Naming a player who renamed or is out of range. No match, no assist, no error text worth trusting.
- Expecting assist to follow a moving assist target across presses. Each press re-reads; hold-to-follow is a per-press affair.

## Related commands

- [/target](target.md)
- [/focus](focus.md)
- [/startattack](startattack.md)
- [/cast](cast.md)

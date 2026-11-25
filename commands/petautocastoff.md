---
command: /petautocastoff
aliases: []
syntax: "/petautocastoff [conditions] <spell name>"
args: "pet spell name whose autocast is turned off"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /petautocastoff

## What it does

Turns autocast OFF for the named pet spell. The quiet-pet counterpart to [/petautocaston](petautocaston.md); third of the triplet with [/petautocasttoggle](petautocasttoggle.md).

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/petautocastoff [conditions] <spell name>
```

## Examples

```text
/petautocastoff Growl
/petautocastoff [mod:shift] Torment
```

## Edge cases

- Standard pre-pull hygiene for tanks and CC: autocast taunts off before the pull, on after.
- Exact name match; spells without autocast support ignore it.
- Persists until changed, so one gated line beats repeating it.

## Common mistakes

- Turning off a spell that was never on and expecting visible feedback. Silence is normal.
- Expecting it to stop a cast already in flight. It changes future autocast behavior only.
- Confusing pet-spell names with player-spell names.

## Related commands

- [/petautocaston](petautocaston.md)
- [/petautocasttoggle](petautocasttoggle.md)
- [/petattack](petattack.md)

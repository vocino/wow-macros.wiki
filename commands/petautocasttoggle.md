---
command: /petautocasttoggle
aliases: []
syntax: "/petautocasttoggle [conditions] <spell name>"
args: "pet spell name whose autocast is flipped"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /petautocasttoggle

## What it does

Flips autocast for the named pet spell: on becomes off, off becomes on. The toggle of the triplet with [/petautocaston](petautocaston.md) and [/petautocastoff](petautocastoff.md).

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/petautocasttoggle [conditions] <spell name>
```

## Examples

```text
/petautocasttoggle Growl
/petautocasttoggle [combat] Spell Lock
```

## Edge cases

- Toggle reads current state, so double-presses undo themselves. For deterministic setup use explicit on/off, not toggle.
- Exact name match; no-autocast spells ignore it.
- Best for manual "flip this one spell" keybinds, not for setup macros where state must be known.

## Common mistakes

- Using toggle in setup where [/petautocaston](petautocaston.md) / [/petautocastoff](petautocastoff.md) would be deterministic.
- Mashing the key and ending where you started.
- Expecting feedback about the new state. There is none; watch the pet bar.

## Related commands

- [/petautocaston](petautocaston.md)
- [/petautocastoff](petautocastoff.md)
- [/petattack](petattack.md)

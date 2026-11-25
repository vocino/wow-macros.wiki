---
command: /dismount
aliases: []
syntax: "/dismount [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /dismount

## What it does

Dismounts your character. The standard first line in gathering, indoors-cast, and "land and act" macros so the follow-up spell or interaction is legal.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/dismount [conditions]
```

## Examples

```text
/dismount
/cast Herbalism
```

```text
/dismount [mounted]
/cast [nomounted] Polymorph
```

## Edge cases

- Already on foot, it is a no-op, so leading with it is always safe.
- Dismounting does not stop casting or clear targets; pair with [/stopcasting](stopcasting.md) or [/cleartarget](cleartarget.md) when the situation needs it.
- Some restricted areas (vehicles, special transports) need [/leavevehicle](leavevehicle.md) instead.

## Common mistakes

- Expecting it to exit vehicles or drop shapeshift forms. Vehicles are [/leavevehicle](leavevehicle.md); forms are [/cancelform](cancelform.md).
- Putting the cast before the dismount and watching it fail with "mounted" errors.
- Assuming dismount is instant everywhere. Standard mounts yes; scripted transports follow their own rules.

## Related commands

- [/leavevehicle](leavevehicle.md)
- [/cancelform](cancelform.md)
- [/cast](cast.md)
- [/stopcasting](stopcasting.md)

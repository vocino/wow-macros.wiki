---
command: /leavevehicle
aliases: []
syntax: "/leavevehicle [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /leavevehicle

## What it does

Exits the vehicle (or vehicle-like transport) you are controlling. The vehicle counterpart to [/dismount](dismount.md), for cannons, drakes, siege engines, and quest transports.

Secure command. Only the one-line index description was inspected; conditional support and combat behavior beyond that are unverified, so treat `secure: true` above as the index-based classification and test in game.

## Syntax

```text
/leavevehicle [conditions]
```

## Examples

```text
/leavevehicle
```

## Edge cases

- Only exits vehicles. Standard mounts need [/dismount](dismount.md); forms need [/cancelform](cancelform.md).
- Scripted sequences may refuse exit until the script allows it; game rules override the macro.
- No-op when not in a vehicle.

## Common mistakes

- Using [/dismount](dismount.md) in a vehicle and staying seated.
- Expecting it to work during locked scripted rides. It exits when the game permits.
- Assuming exit is always safe. Landing zones and fall damage are your problem, not the macro's.

## Related commands

- [/dismount](dismount.md)
- [/cancelform](cancelform.md)
- [/stopmacro](stopmacro.md)

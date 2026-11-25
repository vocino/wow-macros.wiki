---
command: /petautocaston
aliases: []
syntax: "/petautocaston [conditions] <spell name>"
args: "pet spell name whose autocast is turned on"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /petautocaston

## What it does

Turns autocast ON for the named pet spell. One of the triplet with [/petautocastoff](petautocastoff.md) and [/petautocasttoggle](petautocasttoggle.md).

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/petautocaston [conditions] <spell name>
```

## Examples

```text
/petautocaston Growl
/petautocaston [combat] Fire Breath
```

## Edge cases

- Exact pet-spell name; a wrong name silently does nothing.
- Only affects spells that support autocast. Spells without an autocast toggle ignore all three commands.
- State persists until changed; turning it on once per session setup is enough.

## Common mistakes

- Toggling a spell that has no autocast mode and concluding the command is broken.
- Misspelling the pet spell (pet abilities and player abilities with similar names are different lookups).
- Re-sending every press in a damage macro. Harmless but noise; setup belongs in a dedicated line or opener.

## Related commands

- [/petautocastoff](petautocastoff.md)
- [/petautocasttoggle](petautocasttoggle.md)
- [/petattack](petattack.md)

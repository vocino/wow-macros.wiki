---
command: /stopspelltarget
aliases: []
syntax: "/stopspelltarget [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /stopspelltarget

## What it does

Cancels the spell currently being targeted: drops the ground-targeting reticule (or unit-target cursor) without casting. The "put the reticule away" command.

Secure command: accepts conditionals, works in combat. Only the one-line index description was inspected; behavior beyond that is unverified.

## Syntax

```text
/stopspelltarget [conditions]
```

## Examples

```text
/stopspelltarget
/cast Fireball
```

## Edge cases

- Cancels targeting state, not casting state. An already-flying cast needs [/stopcasting](stopcasting.md); a queued-behind spell needs [/cancelqueuedspell](cancelqueuedspell.md).
- Silent no-op when no targeting reticule is up.
- Safe as a hygiene line before re-targeting sequences.

## Common mistakes

- Using it to stop your current cast. Wrong command; see [/stopcasting](stopcasting.md).
- Expecting it to clear your target. Target is untouched; only the pending targeting cursor is dropped. Clearing the target is [/cleartarget](cleartarget.md).

## Related commands

- [/stopcasting](stopcasting.md)
- [/cancelqueuedspell](cancelqueuedspell.md)
- [/cleartarget](cleartarget.md)

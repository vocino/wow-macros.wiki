---
command: /petassist
aliases: []
syntax: "/petassist [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /petassist

## What it does

Sets your pet to Assist mode: it attacks your target when you attack, and holds otherwise. The modern replacement for the removed Aggressive mode (deprecated 4.2; aggressive survives on Classic-only builds).

Secure command: accepts conditionals, works in combat. Only the one-line index description was inspected beyond the deprecation note.

## Syntax

```text
/petassist [conditions]
```

## Examples

```text
/petassist
/petattack
```

## Edge cases

- Assist is the controlled default for group play: pet engages on your engage, never on its own initiative.
- Reaction modes are Assist, [/petdefensive](petdefensive.md), and [/petpassive](petpassive.md). Setting one replaces the other.
- Retail vs Classic: `/petaggressive` is disabled on Retail and Classic-only; prefer `/petassist` everywhere.

## Common mistakes

- Expecting Assist to send the pet without an attack from you. It mirrors your aggression; the explicit send is [/petattack](petattack.md).
- Using `/petaggressive` on Retail. Disabled; use `/petassist`.
- Forgetting mode changes persist. The pet keeps the last mode until told otherwise.

## Related commands

- [/petdefensive](petdefensive.md)
- [/petpassive](petpassive.md)
- [/petaggressive](petaggressive.md)
- [/petattack](petattack.md)

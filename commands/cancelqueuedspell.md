---
command: /cancelqueuedspell
aliases: []
syntax: "/cancelqueuedspell [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /cancelqueuedspell

## What it does

Cancels a spell that is queued but not yet casting (spell-queue window behavior on modern clients). Prevents the queued spell from firing when the current cast ends.

Secure command: accepts conditionals, works in combat. Only the one-line index description was inspected on the `Macro_commands` page; exact client behavior is otherwise unverified, so test in game.

## Syntax

```text
/cancelqueuedspell [conditions]
```

## Examples

```text
/cancelqueuedspell
/stopcasting
/cast Emergency Heal
```

## Edge cases

- Distinct from [/stopcasting](stopcasting.md): that stops the spell already casting; this drops the one waiting behind it.
- With default queue settings the window is short, so this line matters most in the exact "queued the wrong spell" moment.
- Silent no-op when nothing is queued.

## Common mistakes

- Using it to interrupt the current cast. That is [/stopcasting](stopcasting.md).
- Expecting it to clear cooldowns or GCD lockout. It only drops the queued cast.
- Assuming queue-window tuning. That lives in client settings, not in the macro.

## Related commands

- [/stopcasting](stopcasting.md)
- [/stopspelltarget](stopspelltarget.md)
- [/cast](cast.md)

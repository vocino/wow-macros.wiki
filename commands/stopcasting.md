---
command: /stopcasting
aliases: []
syntax: "/stopcasting [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /stopcasting

## What it does

Stops your current cast or channeled spell immediately. The standard "panic button" line placed before an emergency spell so the rescue cast starts now instead of after the current one finishes.

Secure command: accepts conditionals, works in combat. Any conditional target or value on the line is ignored; only whether the conditions match matters.

## Syntax

```text
/stopcasting [conditions]
```

## Examples

```text
/stopcasting
/cast Counterspell
```

```text
/stopcasting [mod:shift]
/cast [mod:shift] Spellsteal
```

## Edge cases

- Pre-2.3 macros needed `/stopcasting` between instant non-GCD spells to chain them; that has not been necessary for a long time. Instant spells chain freely now.
- `/stopcasting` interrupts your own cast. It does not interrupt enemies; that is what [/cast](cast.md) interrupt spells are for.
- As a secure-options consumer, `/stopcasting` ignores the returned value/target and acts purely on whether a clause matched.

## Common mistakes

- Leading every macro with unconditional `/stopcasting` and clipping casts you meant to finish. Gate it behind `[mod:...]` or a specific situation.
- Confusing it with [/stopspelltarget](stopspelltarget.md) (cancels your targeting reticule) or [/stopattack](stopattack.md) (stops auto-attack).
- Expecting it to stop someone else's cast.

## Related commands

- [/cast](cast.md)
- [/stopspelltarget](stopspelltarget.md)
- [/stopattack](stopattack.md)
- [/stopmacro](stopmacro.md)

---
command: /castsequence
aliases: []
syntax: "/castsequence [conditions] [reset=<n | target | combat | shift | alt | ctrl>] <spell-or-item-1, spell-or-item-2, ...>"
args: "optional reset condition, then a comma-separated ordered list of spells/items"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/MACRO_castsequence
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /castsequence

## What it does

Casts one entry per keypress, stepping through a comma-separated list in order and wrapping around at the end. It is the only macro construct that carries state across presses, and therefore the only way to order spells across multiple GCDs.

## Syntax

```text
/castsequence [conditions] [reset=<n | target | combat | shift | alt | ctrl>] <a1, a2, ...>
```

`reset=` controls when the sequence restarts: after `n` seconds without a press, on target change (`target`), on leaving combat (`combat`), or when a modifier is held (`shift` / `alt` / `ctrl`). Modifiers can be combined.

## Examples

```text
/castsequence reset=target Immolate, Corruption, Curse of Agony
/castsequence reset=60 Battle Shout, Commanding Shout
/castsequence reset=combat/shift Judgment, Crusader Strike, Divine Storm
```

## Edge cases

- A failed entry does NOT advance the sequence. If the first spell fails (out of range, no mana, on cooldown), repeated presses keep retrying that same entry until it succeeds or the sequence resets.
- Entries that trigger the GCD each need their own press; off-GCD entries still consume their step.
- Conditions apply to the whole sequence line, not to individual entries.
- `reset=<seconds>` counts from the last press, not the first.

## Common mistakes

- Building a "rotation" that stalls: one entry that is often unusable (cooldown, positional, resource) freezes the whole line until it fires or `reset=` triggers.
- Expecting per-entry conditionals. There are none; use separate `/cast` lines with `;` fallbacks for conditional branching.
- Forgetting that target-swaps do not reset unless `reset=target` is set, leaving the sequence mid-way on a fresh mob.

## Related commands

- [/cast](cast.md)
- [/castrandom](castrandom.md)
- [/stopmacro](stopmacro.md)
- [/target](target.md)

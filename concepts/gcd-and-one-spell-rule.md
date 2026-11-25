---
title: GCD and the one-spell rule
versions: ["Retail", "Classic Era", "Cataclysm Classic"]
patch_verified: "wiki.gg mirror fetched 2026-11-25"
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/Macro_FAQ"
---

# GCD and the one-spell rule

## Definition

One macro execution — everything run by a single button press — can fire at
most one spell that triggers the global cooldown (GCD). Instant spells that do
not trigger the GCD (many utility commands such as `/stopcasting`,
`/startattack`, `/cancelaura`) chain freely alongside it.

## Rules

- A single press casts at most one GCD spell; extra GCD casts on later lines
  do not fire.
- A failed would-be-GCD `/cast` still blocks the lines after it (behavior
  since patch 2.0), so order matters: fallbacks must be structured so a failing
  line cannot wedge the macro.
- Instant non-GCD spells and commands chain freely after (and before) the one
  GCD spell.
- Pre-2.3 macros needed `/stopcasting` between chained instant casts; that
  requirement is long gone.
- The macro still runs start to finish in one frame either way — the rule
  limits effects, not execution.

## Examples

Fires one strike per press, never two:

```macro
#showtooltip Crusader Strike
/startattack [harm,nodead]
/cast [harm,nodead] Crusader Strike
```

One press walks this list one step (second line is the single GCD effect per
press):

```macro
#showtooltip Judgement
/castsequence reset=combat Judgement, Crusader Strike, Judgement
```

## What breaks it

- Stacking two GCD `/cast` lines and expecting both to fire.
- Putting a spell that can fail (out of range, no mana, bad target) ahead of
  the spell you actually want — the failure eats the press.
- Assuming `/castsequence` skips failing entries: a stuck entry blocks until
  it succeeds or the reset fires.

## Related pages

- `../anti-patterns/multi-gcd-one-press.md` — the classic violation.
- `../patterns/castsequence-opener.md` — legal multi-press sequencing.
- `../patterns/startattack-weave.md` — off-GCD weave plus one GCD spell.
- `protected-functions-and-taint.md` — why the secure path enforces this.

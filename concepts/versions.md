---
topic: versions
kind: concept
versions: [retail, classic-era, cata-classic, forever]
patch_verified: null
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
last_checked: 2026-11-25
---

# Versions

## Definition

Retail, Classic Era, Cataclysm Classic, and WoW Forever run different
macro vocabularies on top of one shared core. Every page in this wiki marks
which versions a claim was verified on; anything else is `unknown`, never
guessed. Raw divergence notes live in `raw/version-notes.md` (immutable).

## Rules

- Common core works everywhere: `/cast` `/castsequence` `/use`
  `/cancelaura` `/stopcasting` `/startattack` `/stopattack` `/petattack`
  `/petfollow`, `#showtooltip`, `[help]` `[harm]` `[exists]` `[dead]`
  `[nodead]` `[stance:n]` `[form:n]` `[stealth]` `[combat]`/`[nocombat]`
  `[mod:shift/ctrl/alt]` `[button]`/`[btn:n]` `[equipped:]`
  `[channeling:]` `[group:]` `[mounted]` `[swimming]`
  `[indoors]`/`[outdoors]` `[actionbar:]` `[party]`/`[raid]`, `;` fallbacks.
- Retail adds `[spec:n]` `[talent:]` `[known:]` `[advflyable]` `[flying]`
  `[flyable]` `[pvpcombat]` `[petbattle]` `[house:*]`, `@cursor` `@player`
  `@none`, `/focus`. Slots: 120 general + 30 character-specific (12.1).
- Classic Era has NO `/focus`, NO `@cursor`/`@player` reticle conditionals;
  `[@mouseover]` works. Slots: 18 + 18.
- Cataclysm Classic HAS `[@cursor]` and `[@focus]`/`[target=focus]`; talent
  conditionals use the WotLK-era `talent:` form, not retail `spec:`.
- WoW Forever (interface 16001) uses the modern/Retail macro system; beta
  evidence confirms stance/combat conditionals and `;` fallbacks. Forever
  `[spec:]`/`[talent:]` support and rank-casting syntax are UNRESOLVED.
- No page may claim per-version behavior without a version-stamped source or
  an in-game check. When unknown, write `unknown`.

## Examples

- Portable: `/cast [mod:shift,@mouseover,help,nodead] Flash Heal; Heal`
  works on all four versions (mod + mouseover + help/nodead are core).
- Retail-only: `/cast [@cursor] Blizzard` — Classic Era cannot do this;
  the reticle must be clicked manually there.
- Cata-only spelling: WotLK-era `talent:` tree/column form vs retail
  `spec:` — copy the form your version documents, not the other's.

## What breaks it

- Using `[@focus]` or `[@cursor]` on Classic Era: no focus unit, no reticle
  token — the macro silently does nothing on those clauses.
- Using retail `spec:` conditionals on Cata Classic: wrong talent spelling
  for that client.
- Assuming Forever supports `[spec:]`/`[talent:]`: sources contradict each
  other (CurseForge Macro-builder says excluded; tier-list says modern
  system). Test in game before publishing a Forever macro that uses them.
- Trusting stale slot counts: pre-12.1 "18 slots" figures are obsolete for
  Retail (now 120 + 30).

## Related pages

- [Char limit and macro anatomy](char-limit-and-macro-anatomy.md)
- `raw/version-notes.md` (immutable source clip, core repo)
- Command pages carry per-command `versions:` frontmatter.

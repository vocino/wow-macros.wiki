---
command: /cast
aliases: [/spell]
syntax: "/cast [conditions] <spell name | item name | bagID slot | invSlotID>"
args: "spell name, item name, bag-and-slot pair, or inventory slot ID"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: "2.3.2 (toggleables toggle on /cast; '!' prefix forces cast-on)"
source_urls:
  - https://warcraft.wiki.gg/wiki/MACRO_cast
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /cast

## What it does

Casts a spell at the resolved target. Also accepts item names, bag-and-slot pairs, and inventory slot IDs. When a spell and an item share a name, `/cast` resolves the conflict in favor of the spell (compare [/use](use.md), which prefers the item).

Secure command: accepts [macro conditionals](../concepts/secure-command-options.md) and runs through Blizzard's secure path, so it works in combat.

## Syntax

```text
/cast [conditions] <spell name | item name | bagID slot | invSlotID>
```

`/spell` is an alias with identical behavior.

## Examples

```text
/cast Fireball
/cast [@mouseover,harm][harm] Moonfire
/cast [@cursor] Healing Rain
/cast [mod:shift,@focus,help,nodead] Polymorph; Polymorph
/cast !Stealth
```

## Edge cases

- One GCD spell per keypress. A failed would-be-GCD cast still consumes the press and blocks later `/cast` / `/use` lines in the same macro.
- Instant, off-GCD spells chain freely on one press.
- Toggleable abilities (forms, Stealth, etc.) toggle on `/cast` since patch 2.3.2. Prefix the name with `!` (for example `/cast !Stealth`) to force cast-on and never toggle off.
- Name conflicts resolve to the spell. Use [/use](use.md) when you want the item.
- No wait, pause, or delayed second press: the whole macro executes in one frame. `/castsequence` is the tool for ordered multi-press chains.

## Common mistakes

- Writing conditionals with capital letters (`[Help]` never matches; conditionals are case-sensitive even though the command name is not).
- Listing two GCD spells and expecting both to fire on one press.
- Trying to branch on cooldown, buffs, health, or resources. Those are not testable conditionals; the macro cannot see them.
- Expecting a failed cast to fall through to the next line. It does not; the press is spent.

## Related commands

- [/use](use.md)
- [/castsequence](castsequence.md)
- [/castrandom](castrandom.md)
- [/stopcasting](stopcasting.md)
- [/stopmacro](stopmacro.md)
- [/target](target.md)
- [/focus](focus.md)

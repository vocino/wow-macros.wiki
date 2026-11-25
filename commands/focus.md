---
command: /focus
aliases: []
syntax: "/focus [conditions] [unitId]"
args: "optional unit ID (defaults to current target)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/MACRO_focus
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /focus

## What it does

Saves a focus target: a sticky secondary unit (crowd-control target, interrupt watch, healer pocket) addressable as `@focus` from any later macro. Bare `/focus` with no argument stores your current target.

Secure command: accepts conditionals, works in combat.

> Version note: Classic Era has no `/focus` (verified via Blizzard forum macro threads). Cata Classic and Retail do. Mark per-client availability as unknown unless tested.

## Syntax

```text
/focus [conditions] [unitId]
```

## Examples

```text
/focus
/focus [@mouseover,help,nodead]
/focus [mod:shift,@focus,exists] 
/clearfocus [mod:shift]
```

```text
/cast [@focus,harm,nodead] Polymorph
```

## Edge cases

- Calling `/focus` with no argument and no target does nothing; it never clears. Clearing is [/clearfocus](clearfocus.md).
- Focus persists across target changes until cleared or overwritten, which is exactly what makes it useful and exactly how it goes stale. Re-check focus at pull time.
- `[@focus,help][] player`-style fallback lines in [/target](target.md) depend on a live focus; a dead or missing focus falls through to the fallback.

## Common mistakes

- Assuming focus survives logout or UI reloads in every build. Re-set it per session to be safe.
- Using `/focus` on Classic Era where it does not exist.
- Setting focus once and never noticing the focused mob died three pulls ago.

## Related commands

- [/clearfocus](clearfocus.md)
- [/target](target.md)
- [/cast](cast.md)
- [/stopmacro](stopmacro.md)

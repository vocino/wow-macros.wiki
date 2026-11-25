---
command: /script
aliases: [/run]
syntax: "/script <lua code on one line>"
args: "single line of Lua (semicolons separate statements)"
secure: false
works_in_combat: no
versions: unknown
patch_verified: "9.1.5 (more APIs protected from direct /script calls)"
source_urls:
  - https://warcraft.wiki.gg/wiki/MACRO_script
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /script

## What it does

Executes one line of Lua. `/run` is an identical alias. Everything runs tainted: locals live for that block only, and the sandbox forbids protected effects. It explicitly cannot cast spells, use items, change action bars, or affect targeting, and since patch 9.1.5 more APIs are protected from direct `/script` calls.

Insecure/tainted: never a path to protected effects, and calling protected functions from taint in combat errors. Cosmetic, informational, and UI-layout Lua is the legitimate territory.

## Syntax

```text
/script <lua code on one line>
```

One line only; separate statements with semicolons.

## Examples

```text
/script print("hello")
/run print(UnitName("target"))
/script local n = UnitName("target"); print(n)
```

## Edge cases

- Taint is sticky: once addon/`/script` code touches an execution path, that path stays tainted until reload/relog. Taint-safe post-hooking (`hooksecurefunc`, `Frame:HookScript`) runs after the original without spreading taint.
- Long `/script` blocks freeze the client while they run: the whole macro executes in one frame, so there is no yielding.
- No wait/pause/sleep exists. Looping to "wait" locks the game until the loop ends.

## Common mistakes

- Trying to cast, target, or use items from `/script`. Blocked by design; that logic belongs in secure [/cast](cast.md)-family lines with conditionals.
- Expecting multi-line scripts or persistent locals. One line, one block, locals discarded.
- Assuming `/script` can read cooldowns/auras/health to drive decisions and then act. Even readable values cannot cross into protected actions from taint in combat.
- Writing a long loop and hard-freezing the client.

## Related commands

- [/cast](cast.md)
- [/stopmacro](stopmacro.md)
- [/dump](dump.md)
- [/console](console.md)

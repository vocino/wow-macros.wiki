---
command: /clearfocus
aliases: []
syntax: "/clearfocus [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /clearfocus

## What it does

Clears the focus target set by [/focus](focus.md). Normally gated behind a modifier so routine presses do not drop a focus you are still using.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/clearfocus [conditions]
```

## Examples

```text
/clearfocus [mod:shift]
/focus [nomod] [@mouseover,exists]
```

```text
/clearfocus [target=focus,dead]
```

## Edge cases

- Unconditional `/clearfocus` on a shared keybind wipes focus every press. Always condition it (`[mod:shift]` is the convention).
- Clearing a focus that does not exist is a silent no-op.
- Like [/focus](focus.md), unavailable on Classic Era clients.

## Common mistakes

- Binding bare `/clearfocus` next to focus-cast lines and wondering why focus never sticks.
- Expecting `/focus` with no target to clear. It does not; only `/clearfocus` clears.
- Forgetting stale focus exists. A `[mod:shift]` clear line next to the focus-set line is the standard hygiene pair.

## Related commands

- [/focus](focus.md)
- [/target](target.md)
- [/cleartarget](cleartarget.md)
- [/stopmacro](stopmacro.md)

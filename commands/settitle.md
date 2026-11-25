---
command: /settitle
aliases: []
syntax: "/settitle <title>"
args: "title text to make your active title"
secure: false
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
last_checked: 2026-11-25
---

# /settitle

## What it does

Sets your active character title by name. Title-swap macros for roleplay, achievements, and showing off the newest one.

Only the one-line index description was inspected; exact matching rules are unverified.

## Syntax

```text
/settitle <title>
```

## Examples

```text
/settitle the Brave
```

## Edge cases

- You must own the title; unowned names do nothing.
- Social/cosmetic command: no protected state, runs any time.
- Exact title text as displayed; near-misses silently fail.

## Common mistakes

- Using a title you have not earned and seeing no change.
- Misspelling or mis-capitalizing the title.
- Expecting it to list titles. It only sets; browsing happens in the character UI.

## Related commands

- [/played](played.md)
- [/inspect](inspect.md)

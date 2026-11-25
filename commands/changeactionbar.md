---
command: /changeactionbar
aliases: []
syntax: "/changeactionbar [conditions] <page#>"
args: "action-bar page number to switch to"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /changeactionbar

## What it does

Switches the main action bar to the given page number. The absolute counterpart to [/swapactionbar](swapactionbar.md): go to page N, unconditionally (subject to conditions).

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/changeactionbar [conditions] <page#>
```

## Examples

```text
/changeactionbar 2
/changeactionbar [stance:1] 1; [stance:3] 3
```

## Edge cases

- Page numbers follow the client's bar paging. Combine with `[actionbar:]`/`[bar:]` conditionals to build stance-aware paging without loops.
- It switches the bar; it does not cast anything on it. Follow with the press that uses the newly shown buttons.
- See [/swapactionbar](swapactionbar.md) for two-page toggling.

## Common mistakes

- Expecting it to also fire a button on the new page. Switch first, press second.
- Hard-coding page numbers that another character's layout does not share. Bar pages are per-layout state.
- Trying to page conditionally per spell. Page switching is coarse; per-spell branching belongs on [/cast](cast.md) lines.

## Related commands

- [/swapactionbar](swapactionbar.md)
- [/click](click.md)
- [/cast](cast.md)

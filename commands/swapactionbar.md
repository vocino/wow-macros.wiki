---
command: /swapactionbar
aliases: []
syntax: "/swapactionbar [conditions] <pageA> <pageB>"
args: "two action-bar page numbers to toggle between"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /swapactionbar

## What it does

Toggles the main action bar between two page numbers: on page A it goes to B, on B it goes to A, and from anywhere else it lands on the first listed page. The toggle counterpart to [/changeactionbar](changeactionbar.md).

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/swapactionbar [conditions] <pageA> <pageB>
```

## Examples

```text
/swapactionbar 1 2
/swapactionbar [stance:1] 1 4
```

## Edge cases

- From a third page (neither A nor B), the swap lands on the first listed page. That default is what makes it a reliable "home" key.
- Like `/changeactionbar`, it switches the bar only; the next press uses the new page.
- Conditions gate the toggle; per-spell logic still belongs on cast lines.

## Common mistakes

- Listing the pages in the wrong order and landing on the "away" page from everywhere else.
- Expecting a cast to ride along. Swap first, press second.
- Using it where a single absolute [/changeactionbar](changeactionbar.md) would be clearer.

## Related commands

- [/changeactionbar](changeactionbar.md)
- [/click](click.md)
- [/cast](cast.md)

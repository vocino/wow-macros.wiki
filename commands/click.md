---
command: /click
aliases: []
syntax: "/click [conditions] <WidgetName> [MouseButton] [Down]"
args: "action-button widget name, optional mouse button (default LeftButton), optional down-stroke flag"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: "11.0.2 (macros/macrotext may not /click a button that runs another macro)"
source_urls:
  - https://warcraft.wiki.gg/wiki/MACRO_click
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /click

## What it does

Simulates a click on a named action button widget (`Button:Click`), running whatever that button would do. The mechanism behind the 255-character workaround: chain several buttons together so one press runs a longer program than a single macro body allows.

Secure command: accepts conditionals, works in combat. If the widget is busy (re-entrancy), the click is silently ignored.

## Syntax

```text
/click [conditions] <WidgetName> [MouseButton] [Down]
```

`MouseButton` defaults to `LeftButton`. The `Down` argument distinguishes down-stroke (`1`/`true`) from up-stroke (`0`/`false`) handling.

## Examples

```text
/click ActionButton1
/click [mod:shift] MultiBarBottomLeftButton4 RightButton
/click MyAddonButton
```

## Edge cases

- Since patch 11.0.2, real macros and macrotext may NOT `/click` a button that runs another macro. Chains must bottom out in real buttons, not nested macros.
- Re-entrant clicks are ignored, not queued: clicking a button from inside its own execution path silently does nothing.
- Conditions gate whether the click fires; the clicked button then evaluates its own attributes and macro text independently.

## Common mistakes

- Building macro-to-macro `/click` chains on a post-11.0.2 client and getting silence. Flatten the chain into real buttons.
- Clicking a widget by the wrong name (frame names are case-sensitive paths like `ActionButton1`, not labels).
- Expecting the click to wait for or report the button's result. Fire-and-forget; coordination belongs to [/stopmacro](stopmacro.md) guards and `;` fallbacks.

## Related commands

- [/stopmacro](stopmacro.md)
- [/cast](cast.md)
- [/castsequence](castsequence.md)
- [/changeactionbar](changeactionbar.md)

---
topic: char-limit-and-macro-anatomy
kind: concept
versions: [retail, classic-era, cata-classic, forever]
patch_verified: "3.0.2"
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
  - https://warcraft.wiki.gg/wiki/Macro_FAQ
last_checked: 2026-11-25
---

# Char limit and macro anatomy

## Definition

A macro is up to 255 characters of `/command` lines stored server-side
(since patch 3.0.2), executed top-to-bottom in a single frame on one
hardware keypress. One press yields at most one GCD spell; there is no
wait, pause, or unattended casting.

## Rules

- 255 characters per macro, including conditionals and newlines. Count it.
- One command per line; command names are case-insensitive, but
  `[conditions]` are case-SENSITIVE (`[help]`, never `[Help]`).
- Only secure commands accept `[conditions]`; chat and emotes do not.
- Within one bracket, commas mean AND: `[@mouseover,help,nodead]`.
- Semicolons separate fallback clauses, tried left to right; the first
  clause whose conditions pass wins. `[]` (or a bare clause) is always true.
- A failed would-be-GCD `/cast` still blocks later lines (behavior since
  patch 2.0). Instant non-GCD casts chain freely.
- `/script` and `/run` are one line of tainted Lua: locals die after the
  block, and they cannot cast, use items, change action bars, or affect the
  target (more APIs protected since 9.1.5).
- Macros run only on a player button press — never unattended.
- General macros are account-shared; character macros are per-character.
  Keep names unique so addon/macro references resolve.

## Examples

Fallback chain (heal the mouseover, else the focus, else yourself):

```text
/cast [@mouseover,help,nodead][@focus,help,nodead][@player] Flash Heal
```

Modifier fallback (shift for one spell, anything else for another):

```text
/cast [mod:shift] Blizzard; Frostbolt
```

Overflow workaround: when 255 chars is not enough, split the macro across
action-bar buttons chained with `/click` (each button's macro gets its own
255). Note the 11.0.2 anti-chain rule on Retail: a real macro may not
`/click` a button that runs another macro.

## What breaks it

- Going over 255 chars: the tail is cut and the macro silently misbehaves.
- `[Help]` with a capital H: conditions are case-sensitive, so the clause
  never fires.
- Putting `[dead]` on `/say`: insecure chat commands take no conditions.
- Expecting a pause: there is no `/wait`; all lines run in one frame, and a
  long `/run` freezes the client instead of waiting.
- Expecting two GCD spells in one press: only the first fires; the rest of
  the press is consumed.
- Expecting `/script` to cast: tainted Lua cannot cast/use/target — the call
  is blocked (errors in combat).

## Related pages

- [Versions](versions.md)
- Command pages: `/cast`, `/castsequence`, `/use`, `/stopmacro`, `/click`,
  `/script`, `#show` / `#showtooltip`

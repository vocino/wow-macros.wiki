---
command: /petaggressive
aliases: []
syntax: "/petaggressive"
args: "none"
secure: false
works_in_combat: no
versions: unknown
patch_verified: "4.2 (deprecated; Assist replaced it)"
source_urls:
  - https://wowpedia.fandom.com/wiki/Macro_commands
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /petaggressive

## What it does

Nothing on current clients. Historically set the pet to Aggressive mode (attack anything nearby). Deprecated since patch 4.2, when Assist took its place; the command line is still parsed but performs no action on Retail.

> Status flag: sources disagree in presentation — the `Macro_commands` index lists it as Disabled while pet-mode docs list aggressive as Classic-available. Resolution: Retail-disabled, Classic-present. Per-client status is otherwise unknown; verify in game.

## Syntax

```text
/petaggressive
```

## Examples

```text
/petassist
```

(Use this instead. There is no working aggressive example for Retail.)

## Edge cases

- Parsed but inert on Retail: no error, no effect. Macros containing it otherwise run normally.
- Classic-era builds retain aggressive behavior; cross-client macros should prefer [/petassist](petassist.md), which exists in both worlds.

## Common mistakes

- Copying old guides that use `/petaggressive` and wondering why the pet ignores it on Retail.
- Assuming "disabled" means "error". It is a silent no-op, so the rest of the macro still runs.
- Using it to force engagement. Engagement is [/petattack](petattack.md); willingness is assist/defensive/passive.

## Related commands

- [/petassist](petassist.md)
- [/petdefensive](petdefensive.md)
- [/petpassive](petpassive.md)
- [/petattack](petattack.md)

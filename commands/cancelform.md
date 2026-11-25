---
command: /cancelform
aliases: []
syntax: "/cancelform [conditions]"
args: "none (conditions only)"
secure: true
works_in_combat: yes
versions: unknown
patch_verified: unknown
source_urls:
  - https://warcraft.wiki.gg/wiki/Making_a_macro
last_checked: 2026-11-25
---

# /cancelform

## What it does

Leaves your current shapeshift form (Druid forms, Shadowform, Ghost Wolf, Metamorphosis-era effects, and similar). Documented as instant for Druids since patch 2.3. The standard first line before actions that require caster form, such as drinking a potion.

Secure command: accepts conditionals, works in combat.

## Syntax

```text
/cancelform [conditions]
```

## Examples

```text
/cancelform
/use Super Healing Potion
```

```text
/cancelform [stance:1]
/cast [stance:0] Healing Touch
```

## Edge cases

- Only leaves forms. It cannot enter one; entering is a [/cast](cast.md) of the form spell with `[stance:]`/`[form:]` gating.
- Out of form it is a no-op, so unconditional leading `/cancelform` is safe in mixed-form macros.
- Stance numbers come from `GetShapeshiftForm` ordering per class; exact `form:n` values live on the API pages, not the macro guides, and were not verified here.

## Common mistakes

- Expecting it to pick which form to leave. It leaves whatever is active.
- Forgetting the potion pattern needs the cancel first; drinking while shapeshifted fails without it.
- Hard-coding stance numbers from another class. Numbers are class- and form-specific.

## Related commands

- [/cancelaura](cancelaura.md)
- [/cast](cast.md)
- [/use](use.md)

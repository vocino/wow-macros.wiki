---
topic: secure-command-options
kind: concept
versions: unknown
patch_verified: "2026-11-25 mirror fetch (versions unstated on source page)"
source_urls:
  - https://wowpedia.fandom.com/wiki/Secure_command_options
  - https://wowpedia.fandom.com/wiki/Macro_conditionals
last_checked: 2026-11-25
---

# Secure Command Options

## Definition

Secure command options are the `[conditions]` bracket syntax accepted by secure slash commands (`/cast`, `/use`, `/focus`, `/target`, `/stopmacro`, and others). They let a limited range of information, expressed with macro conditionals, drive which clause of a command executes — e.g. heal if the target is friendly, nuke if it is hostile. The decision runs on Blizzard's secure path at keypress time, so it works in combat; addon Lua making the same decision at runtime would be blocked.

Sources: [Secure command options](https://wowpedia.fandom.com/wiki/Secure_command_options) and [Macro conditionals](https://wowpedia.fandom.com/wiki/Macro_conditionals), fetched 2026-11-25.

## Rules

- An options string is one or more CLAUSES separated by semicolons (`;`).
- Each clause is zero or more CONDITIONS plus a VALUE string. The value must not contain `[`, `]`, or `;`.
- Each condition sits in square brackets and holds zero or more macro conditionals separated by COMMAS — comma means logical AND within one bracket.
- Conditions are evaluated IN ORDER, LEFT TO RIGHT. The FIRST satisfied condition wins, returning its clause value and conditional target; the rest are skipped.
- `[]` — or a clause with no brackets at all (e.g. `; Rejuvenation`) — is always satisfied and acts as the default/fallback.
- If NO condition is satisfied, no value is returned and the command does nothing.
- What the returned value/target means is CONTEXT-DEPENDENT per command: `/stopcasting` ignores the value/target; `/target` ignores the value and uses the target.
- Condition names are case-SENSITIVE (`[help]` works, `[Help]` does not). Command names are case-insensitive.
- The allowlist is CLOSED: only documented conditionals exist. There is no conditional for cooldown, aura, health, mana/resource, or rotation.
- Target tokens (`@unit`, `@cursor`, `@none`, `target=`) assign a one-action target; they do not change your actual target. `@cursor` was added in 7.1.0; `@player`, `@focus`, `@mouseover`, `@target` are confirmed on both source pages.

## Examples

```text
/cast [@mouseover,harm][harm] Moonfire
/cast [@mouseover,help][@focus,help,nodead][@player,mod:alt] Regrowth; Rejuvenation
/stopcasting [mod:alt]
/focus [@mouseover,mod:alt][]
/target [@focus,help][] player
/cast [dead] Resurrection; Heal
/stopmacro [noexists]
```

The second `/cast` shows the canonical three-clause, six-condition pattern (one implicit `[]` fallback): heal your mouseover, else your living focus, else yourself with alt held, else Rejuvenation on your target.

## What breaks it

- Capitalizing a conditional (`[Help]`, `[NoDead]`) — conditions are case-sensitive.
- Leaving no fallback clause when every condition can fail — the command then silently does nothing.
- Putting `[`, `]`, or `;` inside a clause value.
- Expecting a decision the allowlist cannot express: cooldown readiness, aura presence, health/mana thresholds, and rotation priority have no conditional and cannot be branched on. Macros also cannot pause, cast more than one GCD spell per press, or run unattended.
- Confusing look-alikes: `cursor` (dragging a button) vs `@cursor` (ground at pointer); `party` (target in your party, excludes self) vs `group:party` (you are in a party); `pet:name` (hunter pet loadout) vs `petbattle` (in a pet battle); `flyable` (area allows flying; unreliable in Wintergrasp) vs `flying` (you are airborne).

## Related pages

- Conditional reference: one page per conditional under `wiki/conditionals/` (`exists`, `help`, `harm`, `dead`, `party`, `raid`, `unithasvehicleui`, `advflyable`, `canexitvehicle`, `channeling`, `combat`, `equipped`, `flyable`, `flying`, `form`, `group`, `indoors`, `outdoors`, `known`, `mounted`, `pet`, `petbattle`, `pvpcombat`, `resting`, `spec`, `stealth`, `swimming`, `talent` (removed 10.0.0), `actionbar`, `bonusbar`, `button`, `cursor`, `extrabar`, `modifier`, `overridebar`, `possessbar`, `shapeshift`, `vehicleui`).
- Raw source clips: `raw/macro-conditionals.md`, `raw/secure-command-options.md`.

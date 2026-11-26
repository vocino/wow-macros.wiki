---
pattern: hunter-aspect-dance
class: Hunter
spec: any
role: dps
versions: ["Classic Era", "Forever"]
patch_verified: "Classic-era mechanics per wiki.gg mirror fetched 2026-11-25; Forever aspect names untested in game"
char_count: 230
tested_in_game: false
source_urls:
  - "https://warcraft.wiki.gg/wiki/Making_a_macro"
  - "https://warcraft.wiki.gg/wiki/MACRO_cast"
  - "https://wowpedia.fandom.com/wiki/Secure_command_options"
  - "https://wowpedia.fandom.com/wiki/Macro_commands"
  - "https://www.wowhead.com/classic/spell=5118/aspect-of-the-cheetah"
---

# Hunter aspect dance

```macro
#showtooltip [mod:shift] Aspect of the Cheetah; [mod:ctrl] Aspect of the Monkey; Aspect of the Hawk
/dismount [mounted]
/cast [mod:shift,outdoors,nocombat] Aspect of the Cheetah; [mod:ctrl] Aspect of the Monkey; Aspect of the Hawk
```

## What it does

One button runs the whole Hunter aspect rotation. Plain press: dismount if
mounted, then Aspect of the Hawk. Shift-press: Aspect of the Cheetah, but only
outdoors and out of combat. Ctrl-press: Aspect of the Monkey for melee range.
The icon and tooltip follow whichever aspect the current press will cast.

## Why it works

`/dismount` runs before the cast, so the "land and act" order from
[../commands/dismount.md](../commands/dismount.md) holds: dismount first,
cast second, never the reverse. `/dismount` is a no-op on foot, so leading
with it is always safe. Only one `/cast` clause fires per press, so the
one-GCD rule is never at stake, and only one aspect can be active at a time,
so each cast cleanly replaces the last. `shift` reads press-time keyboard
state, `outdoors` and `nocombat` read static player state — all allowlisted
conditionals, no combat values involved.

## What it deliberately does not do

- It does not mount you. Mounting stays on its own keybind — no conditional
  can detect "going far", so the macro only handles the dismount-to-Hawk
  transition.
- It does not auto-detect melee range for Monkey. No conditional tests
  distance, so Monkey stays a manual Ctrl-press.
- It does not Cheetah in combat or indoors. A Shift-press there falls through
  to Hawk on purpose: Cheetah dazes for 4 seconds when struck, and there is
  nothing to outrun indoors.
- It does not pick aspect ranks. Bare names cast your highest rank; Classic
  rank syntax in parentheses is untested on Forever, so ranks are left out
  until verified in game.

## Variations

- Swap `[mod:ctrl]` for `[mod:alt]` if Ctrl collides with a pet or bag
  keybind; mirror the swap in the `#showtooltip` line.
- Drop `,nocombat` from the Cheetah clause if you accept the daze risk and
  want emergency sprint speed while fighting.
- Dungeon-only bar: delete the Cheetah clause entirely (dungeons are indoors,
  so it can never fire there) to save characters.

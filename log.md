# Ingest log

Append-only chronology. Prefix: `## [YYYY-MM-DD] verb | Title`.

## [2026-11-25] ingest | Karpathy LLM-wiki pattern + version-divergence notes

- Clipped pattern source to `raw/karpathy-llm-wiki-pattern.md` (gist
  https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f,
  fetched 2026-11-25): raw/wiki/schema layers, ingest/query/lint ops.
- Clipped divergences to `raw/version-notes.md`: Retail adds
  (spec/talent/known/advflyable/@cursor/@player/@none//focus, 120+30 slots);
  Era lacks focus + reticle tokens; Cata has @cursor/@focus with WotLK-era
  talent: spelling; Forever (16001) modern system, spec/talent + rank syntax
  UNRESOLVED (CurseForge vs tier-list contradiction flagged).
- Wrote `concepts/versions.md` + `concepts/char-limit-and-macro-anatomy.md`
  (concept template: Definition, Rules, Examples, What breaks it, Related).
- Extended `AGENTS.md` (schema): 7 macro-writer rules, ingest/query/lint
  workflows, command/concept/conditional/pattern templates.
- Wrote `index.md` skeleton (commands, conditionals, concepts, patterns,
  anti-patterns).

## [2026-11-25] ingest | Macro commands index + secure/taint + conditionals allowlist

- Prior research (2026-11-25 fetches): full Macro_commands index + secure
  command list, taint model, SecureTemplates/RestrictedEnvironment/Secret
  Values, conditionals allowlist + secure-options syntax, emote rule.
- Open gaps for later writers: exact arg order for index-only commands
  (chat/guild/party/devtools/UI panels); current-Retail validity of
  2010-era FAQ claims; `/castrandom` `/userandom` Retail status;
  per-expansion applicability per claim; SecureHandlers details;
  post-10.0.7 conditional currency; Forever rank/[spec:]/slots questions.

## [2026-11-25] ingest | Macro API + secure/taint clips (raw/macro-api.md, raw/secure-notes.md)

- Clipped global macro rules, per-command syntax, full command/conditional
  inventories to `raw/macro-api.md`; taint model, in-combat classification,
  SecureTemplates/RestrictedEnvironment history, patch history 2.0-12.1.5 to
  `raw/secure-notes.md` (fetched 2026-11-25).
- Basis for all 156 `commands/` pages: every page carries frontmatter
  (command, aliases, syntax, args, secure, works_in_combat, versions,
  patch_verified, source_urls, last_checked) and body sections.

## [2026-11-25] ingest | Macro conditionals + Secure Command Options clips

- Clipped Macro conditionals page to `raw/macro-conditionals.md` and Secure
  Command Options page to `raw/secure-command-options.md` (fetched
  2026-11-25).
- Basis for 38 `conditionals/` pages (one per keyword; worn/stance/bar/btn/mod
  aliases share canonical pages; talent.md documents the removed conditional)
  plus `concepts/secure-command-options.md`.

## [2026-11-25] ingest | Making_a_macro / Macro_FAQ / cast / emote sources

- Researched wiki.gg Making_a_macro, Macro_FAQ, MACRO_cast, MACRO_script, and
  List_of_emotes pages (fetched 2026-11-25).
- Basis for 13 `patterns/` pages (all macros char-counted, max 122 of 255),
  9 `anti-patterns/` pages (wait/pause, cooldown/aura/health/resource
  conditionals, multi-GCD, castrandom rotation, script bypass, autoplay),
  and `concepts/` gcd-and-one-spell-rule, protected-functions-and-taint,
  emotes.

## [2026-11-25] scaffold | index.md content catalog + cross-reference fix

- Built `index.md` as a content-oriented catalog: every one of the 222 pages
  listed with link, one-line summary, versions, and source count, organized
  by commands (156, grouped in 13 subsections), conditionals (38, grouped in
  3), concepts (6), patterns (13), anti-patterns (9), plus raw-source and
  orphan notes.
- Fixed one broken cross-reference found by link scan:
  `commands/cast.md` pointed at nonexistent
  `../conditionals/conditionals.md`; now points at
  `../concepts/secure-command-options.md`.
- `Home.md` remains a placeholder with no inbound links; not cataloged.

## [2026-11-25] lint | post-build link and schema fixes

- Fixed two broken links in `index.md`: the `#show` entry now points at
  `commands/show.md` and the `/focus` entry now points at
  `commands/focus.md` (both previously pointed at nonexistent wiki-root
  files). Full link scan otherwise clean.
- Rewrote `Home.md` from placeholder into a front page pointing at
  `index.md` and the five page areas; updated the orphan note in
  `index.md` accordingly.
- Added missing frontmatter to `concepts/secure-command-options.md`
  (`versions: unknown`, sources + fetch date), per the AGENTS.md concept
  template.
- Corrected the AGENTS.md page templates to match the pages as built
  (conditional and pattern/anti-pattern frontmatter fields), and updated
  the stale "placeholder Home.md" line.
- Encoding check: all wiki/raw `.md` files are valid UTF-8 (non-ASCII
  characters are em-dashes only).
- Standing gaps carried forward: per-expansion applicability mostly
  unknown (allowed, never guessed); `/castrandom` + `/userandom` Retail
  validity unconfirmed; `@pet`/`@party`/`@arena` tokens unverified;
  Forever `[spec:]`/`[talent:]`/rank syntax contradictory sources;
  all 13 patterns `tested_in_game: false` (no game client available).

## [2026-11-25] query | Hunter aspect dance (Hawk/Cheetah/Monkey + dismount)

- New pattern `patterns/hunter-aspect-dance.md` (230 chars, Classic Era +
  Forever, `tested_in_game: false`): plain press dismounts into Hawk,
  Shift-press Cheetahs outdoors out of combat, Ctrl-press Monkeys for
  melee. Cheetah daze (4 sec when struck) and one-aspect-at-a-time
  confirmed via Classic spell data (wowhead spell 5118), added as a
  source. Range cannot be tested by any conditional, so Monkey stays a
  manual modifier; mounting stays on its own keybind.
- Updated `index.md` catalog (14 patterns) for the new page.

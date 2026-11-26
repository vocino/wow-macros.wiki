# Macro wiki index

Content catalog: page + 1-line summary. Read this file first on every
query, then drill into the linked pages. See `AGENTS.md` (schema) and
`log.md` (chronology). Versions `unknown` means unresearched, not
universal — check the page. Source count = distinct external URLs
cited on the page.

## Commands (`commands/` — 156 pages)

### Casting, items, and combat flow

- [/cast](commands/cast.md) — Casts a spell at the resolved target. (versions: unknown; sources: 2)
- [/use](commands/use.md) — Uses an item (trinket, potion, quest item) at the resolved target. (versions: unknown; sources: 2)
- [/castsequence](commands/castsequence.md) — Casts one entry per keypress, stepping through a comma-separated list in order and wrapping around at the end. (versions: unknown; sources: 2)
- [/castrandom](commands/castrandom.md) — Casts one randomly picked entry from a comma-separated list of spells or items per keypress. (versions: unknown; sources: 2)
- [/userandom](commands/userandom.md) — Uses one randomly picked entry from a comma-separated list of items or spells per keypress. (versions: unknown; sources: 2)
- [/cancelaura](commands/cancelaura.md) — Cancels (turns off) a named buff or aura on your own character. (versions: unknown; sources: 2)
- [/cancelform](commands/cancelform.md) — Leaves your current shapeshift form (Druid forms, Shadowform, Ghost Wolf, Metamorphosis-era effects, and similar). (versions: unknown; sources: 1)
- [/cancelqueuedspell](commands/cancelqueuedspell.md) — Cancels a spell that is queued but not yet casting (spell-queue window behavior on modern clients). (versions: unknown; sources: 1)
- [/stopcasting](commands/stopcasting.md) — Stops your current cast or channeled spell immediately. (versions: unknown; sources: 1)
- [/startattack](commands/startattack.md) — Starts auto-attack against a unit, defaulting to your current target. (versions: unknown; sources: 1)
- [/stopattack](commands/stopattack.md) — Stops auto-attack. (versions: unknown; sources: 1)
- [/stopmacro](commands/stopmacro.md) — Halts the current macro at that line when its conditions match. (versions: unknown; sources: 2)
- [/stopspelltarget](commands/stopspelltarget.md) — Cancels the spell currently being targeted: drops the ground-targeting reticule (or unit-target cursor) without casting. (versions: unknown; sources: 1)
- [/click](commands/click.md) — Simulates a click on a named action button widget (`Button:Click`), running whatever that button would do. (versions: unknown; sources: 2)
- [/script](commands/script.md) — Executes one line of Lua. (versions: unknown; sources: 2)
- ["#show"](commands/show.md) — Sets the macro's action-bar icon, cooldown sweep, and range indicator from the named spell or item, including conditional variants. (versions: unknown; sources: 1)
- ["#showtooltip"](commands/showtooltip.md) — Overrides the tooltip shown for the macro button, and supplies icon/cooldown/range feedback like [#show](commands/show.md). (versions: unknown; sources: 1)
- [/usetoy](commands/usetoy.md) — Uses a toy from the Toy Box by name. (versions: unknown; sources: 1)

### Targeting and focus

- [/target](commands/target.md) — Targets a unit by ID or by nearest prefix match on its name within roughly 90 yards (longer in battlegrounds). (versions: unknown; sources: 2)
- [/targetexact](commands/targetexact.md) — Targets a unit only on an exact full-name match. (versions: unknown; sources: 1)
- [/cleartarget](commands/cleartarget.md) — Drops your current target, leaving you with no target. (versions: unknown; sources: 1)
- [/targetenemy](commands/targetenemy.md) — Cycles to the nearest hostile unit, emulating the TAB key. (versions: unknown; sources: 1)
- [/targetenemyplayer](commands/targetenemyplayer.md) — Cycles hostile players only, emulating TAB restricted to players. (versions: unknown; sources: 1)
- [/targetfriend](commands/targetfriend.md) — Cycles to the nearest friendly unit, emulating CTRL-TAB. (versions: unknown; sources: 1)
- [/targetfriendplayer](commands/targetfriendplayer.md) — Cycles friendly players only, emulating CTRL-TAB restricted to players. (versions: unknown; sources: 1)
- [/targetlastenemy](commands/targetlastenemy.md) — Restores your last hostile target. (versions: unknown; sources: 1)
- [/targetlastfriend](commands/targetlastfriend.md) — Restores your last friendly target. (versions: unknown; sources: 1)
- [/targetlasttarget](commands/targetlasttarget.md) — Restores your previous target, toggling back after a target switch. (versions: unknown; sources: 1)
- [/targetparty](commands/targetparty.md) — Cycles the nearest party members one per press. (versions: unknown; sources: 1)
- [/targetraid](commands/targetraid.md) — Cycles the nearest raid members one per press. (versions: unknown; sources: 1)
- [/assist](commands/assist.md) — Targets the target of the named entity, or of your current target when no argument is given. (versions: unknown; sources: 1)
- [/focus](commands/focus.md) — Saves a focus target: a sticky secondary unit (crowd-control target, interrupt watch, healer pocket) addressable as `@focus` from any later macro. (versions: unknown; sources: 2)
- [/clearfocus](commands/clearfocus.md) — Clears the focus target set by [/focus](commands/focus.md). (versions: unknown; sources: 2)
- [/targetmarker](commands/targetmarker.md) — Sets or clears a target marker (skull, cross, and so on) on the current target. (versions: unknown; sources: 1)
- [/worldmarker](commands/worldmarker.md) — Places world markers in the world. (versions: unknown; sources: 1)
- [/clearworldmarker](commands/clearworldmarker.md) — Clears world markers placed in the world. (versions: unknown; sources: 1)

### Pets

- [/petattack](commands/petattack.md) — Sends your pet to attack a unit, defaulting to your current target. (versions: unknown; sources: 1)
- [/petfollow](commands/petfollow.md) — Calls your pet back to follow you, cancelling its current attack. (versions: unknown; sources: 1)
- [/petstay](commands/petstay.md) — Orders your pet to hold its current location. (versions: unknown; sources: 1)
- [/petmoveto](commands/petmoveto.md) — Brings up the ground-targeting reticule; your pet moves to wherever you click. (versions: unknown; sources: 1)
- [/petpassive](commands/petpassive.md) — Sets your pet to Passive mode: it never engages on its own and breaks off only on command. (versions: unknown; sources: 1)
- [/petdefensive](commands/petdefensive.md) — Sets your pet to Defensive mode: it attacks what attacks you or it, and otherwise holds. (versions: unknown; sources: 1)
- [/petassist](commands/petassist.md) — Sets your pet to Assist mode: it attacks your target when you attack, and holds otherwise. (versions: unknown; sources: 1)
- [/petaggressive](commands/petaggressive.md) — Nothing on current clients. (versions: unknown; sources: 2)
- [/petautocaston](commands/petautocaston.md) — Turns autocast ON for the named pet spell. (versions: unknown; sources: 1)
- [/petautocastoff](commands/petautocastoff.md) — Turns autocast OFF for the named pet spell. (versions: unknown; sources: 1)
- [/petautocasttoggle](commands/petautocasttoggle.md) — Flips autocast for the named pet spell: on becomes off, off becomes on. (versions: unknown; sources: 1)
- [/petdismiss](commands/petdismiss.md) — Dismisses your active combat pet. (versions: unknown; sources: 1)
- [/summonpet](commands/summonpet.md) — Summons a companion battle pet by name. (versions: unknown; sources: 1)
- [/dismisspet](commands/dismisspet.md) — Dismisses your active companion battle pet. (versions: unknown; sources: 1)
- [/randompet](commands/randompet.md) — Summons a random non-combat companion pet from your collection. (versions: unknown; sources: 1)
- [/randomfavoritepet](commands/randomfavoritepet.md) — Summons a random pet from your favorited battle pets. (versions: unknown; sources: 1)

### Equipment

- [/equip](commands/equip.md) — Equips an item into its default equipment slot by name. (versions: unknown; sources: 1)
- [/equipslot](commands/equipslot.md) — Equips an item into an explicit equipment slot by number. (versions: unknown; sources: 1)
- [/equipset](commands/equipset.md) — Equips a whole saved Equipment Manager set by name in one line. (versions: unknown; sources: 1)
- [/settitle](commands/settitle.md) — Sets your active character title by name. (versions: unknown; sources: 1)

### Movement and travel

- [/dismount](commands/dismount.md) — Dismounts your character. (versions: unknown; sources: 2)
- [/leavevehicle](commands/leavevehicle.md) — Exits the vehicle (or vehicle-like transport) you are controlling. (versions: unknown; sources: 1)
- [/follow](commands/follow.md) — Makes your character follow the currently selected target. (versions: unknown; sources: 1)

### Macro UI, action bars, help

- [/macro](commands/macro.md) — Opens the Macro interface window. (versions: unknown; sources: 1)
- [/macrohelp](commands/macrohelp.md) — Shows the macro help message. (versions: unknown; sources: 1)
- [/changeactionbar](commands/changeactionbar.md) — Switches the main action bar to the given page number. (versions: unknown; sources: 1)
- [/swapactionbar](commands/swapactionbar.md) — Toggles the main action bar between two page numbers: on page A it goes to B, on B it goes to A, and from anywhere else it lands on the first listed page. (versions: unknown; sources: 1)
- [/help](commands/help.md) — Shows the basic in-game command help message. (versions: unknown; sources: 1)
- [/inspect](commands/inspect.md) — Opens the Inspection UI for the currently selected target, showing their gear and talents where the game permits. (versions: unknown; sources: 1)

### Chat and channels

- [/say](commands/say.md) — Sends a message to the immediate local area around your character. (versions: unknown; sources: 1)
- [/yell](commands/yell.md) — Sends a message to all players in the zone. (versions: unknown; sources: 1)
- [/whisper](commands/whisper.md) — Sends a private whisper to a player. (versions: unknown; sources: 1)
- [/reply](commands/reply.md) — Replies to the last player who whispered you. (versions: unknown; sources: 1)
- [/party](commands/party.md) — Sends a chat message to your party. (versions: unknown; sources: 1)
- [/raid](commands/raid.md) — Sends a chat message to your raid. (versions: unknown; sources: 1)
- [/rw](commands/rw.md) — Sends a raid warning, shown prominently to the raid. (versions: unknown; sources: 1)
- [/officer](commands/officer.md) — Sends a message to the guild officer channel. (versions: unknown; sources: 1)
- [/guild](commands/guild.md) — Sends a chat message to your guild. (versions: unknown; sources: 1)
- [/battleground](commands/battleground.md) — Sends a chat message to the battleground. (versions: unknown; sources: 1)
- [/announce](commands/announce.md) — Toggles channel announcements for user-created chat channels. (versions: unknown; sources: 1)
- [/csay](commands/csay.md) — Sends chat text to a channel referenced by number only, not by name. (versions: unknown; sources: 1)
- [/join](commands/join.md) — Joins a user-created chat channel, creating it if it does not exist. (versions: unknown; sources: 1)
- [/leave](commands/leave.md) — Leaves a user-created chat channel. (versions: unknown; sources: 1)
- [/chathelp](commands/chathelp.md) — Lists commonly used chat commands in game. (versions: unknown; sources: 1)
- [/chatinvite](commands/chatinvite.md) — Invites a user to a user-created chat channel. (versions: unknown; sources: 1)
- [/chatlist](commands/chatlist.md) — Lists users in a channel, or the channels you have joined when used bare. (versions: unknown; sources: 1)
- [/chatlog](commands/chatlog.md) — Enables or disables chat logging to a file. (versions: unknown; sources: 1)
- [/resetchat](commands/resetchat.md) — Resets chat settings to default, undoing window and channel customization. (versions: unknown; sources: 1)
- [/ban](commands/ban.md) — Bans a user from a user-created chat channel. (versions: unknown; sources: 1)
- [/unban](commands/unban.md) — Unbans a user from a user-created channel. (versions: unknown; sources: 1)
- [/ckick](commands/ckick.md) — Kicks a user from a user-created chat channel. (versions: unknown; sources: 1)
- [/moderator](commands/moderator.md) — Grants moderation rights in a user-created channel. (versions: unknown; sources: 1)
- [/unmoderator](commands/unmoderator.md) — Removes moderation rights from a user in a user-created channel. (versions: unknown; sources: 1)
- [/mute](commands/mute.md) — Prevents a user from speaking in a user-created channel. (versions: unknown; sources: 1)
- [/unmute](commands/unmute.md) — Allows a muted user to speak in a user-created channel again. (versions: unknown; sources: 1)
- [/owner](commands/owner.md) — Displays or changes the owner of a user-created channel. (versions: unknown; sources: 1)
- [/password](commands/password.md) — Sets or removes the password on a user-created channel. (versions: unknown; sources: 1)
- [/afk](commands/afk.md) — Marks you Away From Keyboard, auto-replying to whispers. (versions: unknown; sources: 1)
- [/dnd](commands/dnd.md) — Marks you Do Not Disturb, signalling you do not want whispers. (versions: unknown; sources: 1)

### Group, loot, and instances

- [/invite](commands/invite.md) — Invites a player to your party or raid. (versions: unknown; sources: 1)
- [/uninvite](commands/uninvite.md) — Removes a player from your party or raid. (versions: unknown; sources: 1)
- [/requestinvite](commands/requestinvite.md) — Requests an invite to the specified group. (versions: unknown; sources: 1)
- [/promote](commands/promote.md) — Promotes a member to party or raid leader. (versions: unknown; sources: 1)
- [/mainassist](commands/mainassist.md) — Sets the main assist for the party or raid. (versions: unknown; sources: 1)
- [/mainassistoff](commands/mainassistoff.md) — Clears the main assist assignment. (versions: unknown; sources: 1)
- [/maintank](commands/maintank.md) — Sets the main tank for the party or raid. (versions: unknown; sources: 1)
- [/maintankoff](commands/maintankoff.md) — Clears the main tank assignment. (versions: unknown; sources: 1)
- [/readycheck](commands/readycheck.md) — Performs a ready check for the party or raid. (versions: unknown; sources: 1)
- [/group](commands/group.md) — Sets the loot method to Group Loot. (versions: unknown; sources: 1)
- [/ffa](commands/ffa.md) — Sets the loot method to Free For All. (versions: unknown; sources: 1)
- [/master](commands/master.md) — Sets the loot method to Master Loot with the named player as master. (versions: unknown; sources: 1)
- [/threshold](commands/threshold.md) — Sets the loot threshold quality for rolling. (versions: unknown; sources: 1)
- [/loot](commands/loot.md) — Opens Blizzard loot UI handling. (versions: unknown; sources: 1)
- [/forfeit](commands/forfeit.md) — Forfeits the current duel. (versions: unknown; sources: 1)
- [/duel](commands/duel.md) — Challenges the current target player to a duel. (versions: unknown; sources: 1)
- [/trade](commands/trade.md) — Opens a trade window with your current target. (versions: unknown; sources: 1)
- [/dungeonfinder](commands/dungeonfinder.md) — Opens the Dungeon Finder UI panel. (versions: unknown; sources: 1)
- [/raidfinder](commands/raidfinder.md) — Opens the Raid Finder UI panel. (versions: unknown; sources: 1)
- [/raidinfo](commands/raidinfo.md) — Shows saved instances and Instance IDs. (versions: unknown; sources: 1)

### Guild management

- [/guildinvite](commands/guildinvite.md) — Invites a player to the guild. (versions: unknown; sources: 1)
- [/guildremove](commands/guildremove.md) — Removes a member from the guild. (versions: unknown; sources: 1)
- [/guildpromote](commands/guildpromote.md) — Promotes a guild member to a higher rank. (versions: unknown; sources: 1)
- [/guilddemote](commands/guilddemote.md) — Demotes a guild member to a lower rank. (versions: unknown; sources: 1)
- [/guildleader](commands/guildleader.md) — Makes another member the Guild Master, transferring leadership. (versions: unknown; sources: 1)
- [/guildquit](commands/guildquit.md) — Removes you from the guild. (versions: unknown; sources: 1)
- [/guilddisband](commands/guilddisband.md) — Disbands the guild. (versions: unknown; sources: 1)
- [/guildmotd](commands/guildmotd.md) — Sets the guild Message of the Day. (versions: unknown; sources: 1)
- [/guildinfo](commands/guildinfo.md) — Displays guild information. (versions: unknown; sources: 1)
- [/guildroster](commands/guildroster.md) — Opens the Guild window showing the roster. (versions: unknown; sources: 1)
- [/guildfinder](commands/guildfinder.md) — Opens the Guild Finder UI panel. (versions: unknown; sources: 1)

### PvP

- [/pvp](commands/pvp.md) — Toggles your attackable-by-players PvP flag. (versions: unknown; sources: 1)
- [/wargame](commands/wargame.md) — Starts a War Game, an arranged PvP match. (versions: unknown; sources: 1)

### Social lists

- [/friend](commands/friend.md) — Adds the named player to your Friends list. (versions: unknown; sources: 1)
- [/removefriend](commands/removefriend.md) — Removes the named player from your Friends list. (versions: unknown; sources: 1)
- [/ignore](commands/ignore.md) — Adds the named player to your ignore list, blocking their whispers and chat. (versions: unknown; sources: 1)
- [/unignore](commands/unignore.md) — Removes the named player from your ignore list, restoring their chat. (versions: unknown; sources: 1)
- [/who](commands/who.md) — Lists players matching the given filters. (versions: unknown; sources: 1)

### Emotes, RP, and fun

- [/emote](commands/emote.md) — Performs an emote with the given text. (versions: unknown; sources: 1)
- [/e](commands/e.md) — Emits your name plus the text to nearby players; the opposite faction sees a generic strange-gestures line. (versions: unknown; sources: 1)
- [/random](commands/random.md) — Rolls dice in chat: bare `/random` rolls 1-100, `/random X` rolls 1-X, and `/random X Y` rolls X-Y. (versions: unknown; sources: 1)

### System and devtools

- [/logout](commands/logout.md) — Logs out to the character select screen. (versions: unknown; sources: 1)
- [/quit](commands/quit.md) — Exits the game. (versions: unknown; sources: 1)
- [/reload](commands/reload.md) — Reloads the UI. (versions: unknown; sources: 1)
- [/console](commands/console.md) — Views or changes client options and system commands. (versions: unknown; sources: 1)
- [/api](commands/api.md) — Queries the in-game WoW API documentation from the client. (versions: unknown; sources: 1)
- [/dump](commands/dump.md) — Displays the value of a variable for debugging. (versions: unknown; sources: 1)
- [/eventtrace](commands/eventtrace.md) — Traces in-game events as they fire. (versions: unknown; sources: 1)
- [/framestack](commands/framestack.md) — Shows the frames under the cursor for UI debugging. (versions: unknown; sources: 1)
- [/tableinspect](commands/tableinspect.md) — Opens the table inspector for Lua tables. (versions: unknown; sources: 1)
- [/timetest](commands/timetest.md) — Benchmarking command; shows FPS figures. (versions: unknown; sources: 1)
- [/time](commands/time.md) — Displays the current time. (versions: unknown; sources: 1)
- [/played](commands/played.md) — Shows how long the character has been logged in. (versions: unknown; sources: 1)
- [/combatlog](commands/combatlog.md) — Enables or disables combat logging to a file. (versions: unknown; sources: 1)
- [/enableaddons](commands/enableaddons.md) — Enables all addons and reloads the UI. (versions: unknown; sources: 1)
- [/disableaddons](commands/disableaddons.md) — Disables all addons and reloads the UI. (versions: unknown; sources: 1)
- [/stopwatch](commands/stopwatch.md) — Opens the Stopwatch UI panel. (versions: unknown; sources: 1)
- [/calendar](commands/calendar.md) — Opens the Calendar UI panel. (versions: unknown; sources: 1)
- [/achievements](commands/achievements.md) — Opens the Achievements UI panel. (versions: unknown; sources: 1)
- [/usetalents](commands/usetalents.md) — Nothing. (versions: unknown; sources: 1)
- [/share](commands/share.md) — Opens the share UI (historically posting to Twitter). (versions: unknown; sources: 1)


## Conditionals (`conditionals/` — 38 pages)

### Unit state (tests the temporary target)

- [exists](conditionals/exists.md) — Whether the temporary target (default `@target`) exists. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [dead](conditionals/dead.md) — Whether the temporary target (default `@target`) exists and is dead (roughly `UnitIsDeadOrGhost`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [help](conditionals/help.md) — Whether the temporary target (default `@target`) exists and can be targeted by helpful spells (roughly `UnitCanAssist`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [harm](conditionals/harm.md) — Whether the temporary target (default `@target`) exists and can be targeted by harmful spells (roughly `UnitCanAttack`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [party](conditionals/party.md) — Whether the temporary target (default `@target`) exists and is in your party (roughly `UnitInParty`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [raid](conditionals/raid.md) — Whether the temporary target (default `@target`) exists and is in your raid (roughly `UnitInRaid`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [unithasvehicleui](conditionals/unithasvehicleui.md) — Whether the temporary target (default `@target`) exists and is in a vehicle with a vehicle UI (roughly `UnitInVehicle`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)

### Player state

- [combat](conditionals/combat.md) — Whether you are in combat (roughly `InCombatLockdown` / `UnitAffectingCombat("player")`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [pvpcombat](conditionals/pvpcombat.md) — Whether PvP talents are usable (you are in PvP combat). (versions: added 7.3.0 (2017-08-29); sources: 2)
- [stealth](conditionals/stealth.md) — Whether you are stealthed (roughly `IsStealthed`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [mounted](conditionals/mounted.md) — Whether you are mounted (roughly `IsMounted`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [swimming](conditionals/swimming.md) — Whether you are submerged/swimming (roughly `IsSubmerged`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [indoors](conditionals/indoors.md) — Whether you are indoors (roughly `IsIndoors`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [outdoors](conditionals/outdoors.md) — Whether you are outdoors (roughly `IsOutdoors`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [resting](conditionals/resting.md) — Whether you are in a rested zone (roughly `IsResting`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [flyable](conditionals/flyable.md) — Whether the area allows flying. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [flying](conditionals/flying.md) — Whether you are mounted (or in flight form) AND airborne (roughly `IsFlying`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [advflyable](conditionals/advflyable.md) — Whether you are in an area where advanced flying (Dragonriding) is available (roughly `IsAdvancedFlyableArea`). (versions: added 10.0.7 (2023-03-21); sources: 2)
- [canexitvehicle](conditionals/canexitvehicle.md) — Whether you are in a vehicle that you are able to exit. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [channeling](conditionals/channeling.md) — Whether you are channeling a spell — any spell with bare `[channeling]`, or a named spell with `[channeling:spellName]` (roughly `UnitChannelInfo("player")`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [known](conditionals/known.md) — Whether you know the named spell (by name or spell ID; roughly `GetSpellInfo` / `IsPlayerSpell`). (versions: added 10.0.2 (2022-11-15); sources: 2)
- [spec](conditionals/spec.md) — Whether your active specialization is the nth spec (roughly `GetSpecialization`), or any of the listed specs with `[spec:n1/n2]`. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [talent](conditionals/talent.md) — Nothing — this conditional was REMOVED in patch 10.0.0. (versions: added 6.0.2 (2014-10-14), removed 10.0.0 (2022-10-25); sources: 2)
- [pet](conditionals/pet.md) — Whether your active hunter pet matches the given name or family (per `UnitCreatureFamily("pet")`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [petbattle](conditionals/petbattle.md) — Whether you are in a pet battle (roughly `C_PetBattles.IsInBattle`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [equipped](conditionals/equipped.md) — Whether an item of the given type is equipped on you (roughly `IsEquippedItemType`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [group](conditionals/group.md) — Whether *you* are grouped: bare `[group]` for any group, `[group:party]` for a party, `[group:raid]` for a raid (roughly `IsInGroup` / `IsInRaid`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [form](conditionals/form.md) — Whether you are in shapeshift form number `n` (per `GetShapeshiftForm`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)

### UI state

- [actionbar](conditionals/actionbar.md) — Whether action-bar page `n` is currently shown (roughly `GetActionBarPage`), or any listed page with `[bar:n1/n2/...]`. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [bonusbar](conditionals/bonusbar.md) — Whether a bonus action bar is visible, optionally a specific bonus bar `n`. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [button](conditionals/button.md) — Which mouse button triggered the click (roughly `OnClick`): 1 = left, 2 = right, 3 = middle, 4/5+ = extra buttons — or a virtual click name. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [cursor](conditionals/cursor.md) — Whether you are dragging an action button — an item, spell, or macro on the cursor (roughly `GetCursorInfo`). (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [extrabar](conditionals/extrabar.md) — Whether the extra action button is visible. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [modifier](conditionals/modifier.md) — Whether a keyboard modifier is held: bare `[modifier]`/`[mod]` for any modifier, `[mod:key]` for a specific key (`shift`, `ctrl`, `alt`, `lshift`, `rshift`, ...), or `[mod:action]` for any `IsModifiedClick` action title. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [overridebar](conditionals/overridebar.md) — Whether an override bar is replacing your main action bar. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [possessbar](conditionals/possessbar.md) — Whether a possess bar is visible. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [shapeshift](conditionals/shapeshift.md) — Whether a temporary shapeshift bar is replacing your main action bar. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)
- [vehicleui](conditionals/vehicleui.md) — Whether a vehicle UI is active on your screen. (versions: unknown (page lineage 2.0.1-10.0.7); sources: 2)


## Concepts (`concepts/` — 6 pages)

- [char-limit-and-macro-anatomy](concepts/char-limit-and-macro-anatomy.md) — A macro is up to 255 characters of `/command` lines stored server-side (since patch 3.0.2), executed top-to-bottom in a single frame on one hardware keypress. (versions: [retail, classic-era, cata-classic, forever]; sources: 2)
- [emotes](concepts/emotes.md) — Two emote tools: free-text `/e` roleplay lines and ~200 canned slash commands like `/dance`; both are GCD-free and mix with chat and `/cast` lines. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 3)
- [gcd-and-one-spell-rule](concepts/gcd-and-one-spell-rule.md) — One macro execution — everything run by a single button press — can fire at most one spell that triggers the global cooldown (GCD). (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [protected-functions-and-taint](concepts/protected-functions-and-taint.md) — The client divides code into secure and tainted paths. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 5)
- [secure-command-options](concepts/secure-command-options.md) — Secure command options are the `[conditions]` bracket syntax accepted by secure slash commands (`/cast`, `/use`, `/focus`, `/target`, `/stopmacro`, and others). (versions: unstated on page; sources: 2)
- [versions](concepts/versions.md) — Retail, Classic Era, Cataclysm Classic, and WoW Forever run different macro vocabularies on top of one shared core. (versions: [retail, classic-era, cata-classic, forever]; sources: 2)

## Patterns (`patterns/` — 14 pages)

- [cancelaura-toggle](patterns/cancelaura-toggle.md) — Normal press casts Ice Block; Shift-press cancels the Ice Block aura early so you can act again. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [castsequence-opener](patterns/castsequence-opener.md) — Each press casts the next spell in the list: Judgement, then Crusader Strike, then Judgement. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [cursor-aoe](patterns/cursor-aoe.md) — Drops Healing Rain at the ground under the mouse pointer with no reticle click — one press, spell lands where you point. (versions: ["Retail", "Cataclysm Classic"]; sources: 3)
- [focus-interrupt](patterns/focus-interrupt.md) — Interrupts the focus target when it is hostile and alive; otherwise interrupts the current target under the same conditions. (versions: ["Retail", "Cataclysm Classic"]; sources: 3)
- [focus-set-and-cc](patterns/focus-set-and-cc.md) — Alt-mouseover sets a new focus; otherwise the first press keeps an existing focus or stores the current target. (versions: ["Retail", "Cataclysm Classic"]; sources: 3)
- [harm-help-dual](patterns/harm-help-dual.md) — One button nukes enemies and heals allies: Moonfire on a hostile mouseover or target, Regrowth on a friendly mouseover or target. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 3)
- [hunter-aspect-dance](patterns/hunter-aspect-dance.md) — One button runs the Hunter aspect rotation: Hawk by default with dismount, Shift-Cheetah outdoors out of combat, Ctrl-Monkey for melee range. (versions: ["Classic Era", "Forever"]; sources: 5)
- [modifier-focus-sheep](patterns/modifier-focus-sheep.md) — Normal press Polymorphs the current target; Shift-press Polymorphs the focus target instead. (versions: ["Retail", "Cataclysm Classic"]; sources: 3)
- [mouseover-heal](patterns/mouseover-heal.md) — Casts Regrowth on the mouseover target when it is friendly and alive, else on the current target when friendly and alive, else on yourself. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 3)
- [pet-attack-follow](patterns/pet-attack-follow.md) — Sends the pet to attack the mouseover enemy (or current target as fallback). (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [stance-gap-closer](patterns/stance-gap-closer.md) — Presses the stance-appropriate gap closer: Charge in Battle Stance, Intercept in Berserker Stance. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [startattack-weave](patterns/startattack-weave.md) — Every press ensures melee auto-attack is running against a hostile living target, then fires Crusader Strike. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [stopcasting-panic](patterns/stopcasting-panic.md) — Normal press interrupts the enemy target. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [travel-form-fallback](patterns/travel-form-fallback.md) — One key picks the fastest legal form: swim form in water, Cat Form indoors, Travel Form outdoors. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)

## Anti-patterns (`anti-patterns/` — 9 pages)

- [aura-conditional-macros](anti-patterns/aura-conditional-macros.md) — Only `channeling[:spellName]` reads player cast state, and that is not aura state — no conditional tests buffs or debuffs on any unit. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [castrandom-smart-rotation](anti-patterns/castrandom-smart-rotation.md) — Even where the commands parse, the choice is random — never "best". (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [cooldown-conditional-macros](anti-patterns/cooldown-conditional-macros.md) — The conditional list is closed: only listed keywords work, and cooldown state is deliberately absent. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [health-conditional-macros](anti-patterns/health-conditional-macros.md) — The closest real keywords are binary: `dead` (dead or not) and `help`/`harm` (can receive the spell type or not). (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [multi-gcd-one-press](anti-patterns/multi-gcd-one-press.md) — One press fires at most one GCD spell. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 1)
- [resource-conditional-macros](anti-patterns/resource-conditional-macros.md) — Static loadout facts (`equipped:`, `known:`, `spec:`, `form:`) are readable; live combat values (mana, combo points, rage) are not. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [script-cast-bypass](anti-patterns/script-cast-bypass.md) — `/script` executes tainted Lua: it may never trigger a protected effect such as casting or targeting. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [unattended-autoplay](anti-patterns/unattended-autoplay.md) — Macros run only on a human button press — unattended casting is blocked by policy, and the 11.0.2 rule forbids real macros from `/click`-ing buttons that run another macro, closing the classic chain loophole. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)
- [wait-pause-macros](anti-patterns/wait-pause-macros.md) — A macro runs start to finish in a single frame on one button press. (versions: ["Retail", "Classic Era", "Cataclysm Classic"]; sources: 2)

## Raw sources (core repo `raw/`, immutable)

- `raw/macro-api.md` — global macro rules, per-command syntax, full command/conditional inventories (fetched 2026-11-25).
- `raw/secure-notes.md` — taint model, in-combat classification, SecureTemplates/RestrictedEnvironment history (fetched 2026-11-25).
- `raw/macro-conditionals.md` — Macro conditionals page clip (fetched 2026-11-25).
- `raw/secure-command-options.md` — Secure Command Options page clip (fetched 2026-11-25).
- `raw/karpathy-llm-wiki-pattern.md` — LLM-wiki pattern clip (Karpathy gist, fetched 2026-11-25).
- `raw/version-notes.md` — Retail/Classic/Cata/Forever divergence notes.

## Orphan / unlinked notes

- [Home](Home.md) is the wiki front page; it points at this catalog.


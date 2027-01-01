---
title: Version History
description: All the changelogs
published: true
date: '2027-01-01T17:48:53.725Z'
tags: []
editor: markdown
dateCreated: '2023-03-18T17:09:04.395Z'
---

#1.5.4
## New stuff

-   Added **[Swarm Potion](https://wiki.heroesofumbra.com/items/swarm-potion) and [Repel Potion](https://wiki.heroesofumbra.com/items/repel-potion)** to control mob spawn rates. Spawn rates are slightly reduced in non-rebirth play. Some tricky platforming maps have had mobs removed.

-   Added the boss defeated banner/results to story bosses, instead of just the Orb Garden boss.

-   Players may switch an in-progress server to rebirth mode whenever someone rebirths. Non-rebirth players will get an item to automatically rebirth if they'd like (regardless of game progress).

-   Rebalanced some factory maps: more powerful fans, slightly less frustrating platforming for non-rebirth.

-   Better controller support: glyph names appear in the HUD, with options to swap xbox/nintendo/playstation, just text, no icons at the moment.

## Balance

-   Mage nerf: I previously buffed Fireball. That's dialed back a bit slightly. (it was stronger than Frost Wave! Which costs twice as much.) Rank 9 went from 360% -> 300%

-   Mage buff: Bolt goes from 375% -> 650% to accommodate its expensive cost and difficulty targeting.

-   Mage buff: Frost Wave got a damage boost from 280% -> 700% and omitted the forced 1s cooldown.

-   Corrected Hot Tea regen. It can stack with Cruelty now.

## Bugfixes

-   Fixed fans push strength. They're now back to where they were before.

-   Resolved an issue where a story boss defeated could sometimes skip the cutscene trigger in multiplayer.

-   Hazards (Icicles, Fireballs from the ceiling) didn't work in maps without enemies

-   Fixed a bad keybinding in the settings.ini file causing a crash

-   Tuned multiplayer position updates to be less jerky. These are much smoother now: since the last update dropped packet sizes by about half, I upped the frequency of player position packets from 20hz to 30hz.

-   Network players that switch maps should disappear immediately, instead of lingering for 2s or so.

## Dreamstone

-   If there's an error connecting, there's a details page you can access on the website for more information... assuming you're able to access the internet.

-   Players moved off dreamstone back to local saves are considered "archived" on the service. They can be restored, or swapped for another set of characters.

-   Added options to explicitly retry if there's an issue connecting.

-   Added a TOS/Privacy Policy page

# 1.5.3
## Orb Gardens

-   Medusa's Poison Gas is nerfed slightly. Instead of poison clouds stacking damage, the damage ramps up over time.

-   Medusa drops more poison clouds in harder gardens: up to about twice as many by rank 100, and 2.5x by rank 150.

-   Medusa's curse got a big buff. It now blocks all healing for some time, scaled by Orb Rank (5 -> 20 seconds)

-   Garden monsters drop 40% more money.

-   Monsters no longer spawn right on top of you.

-   The seams between garden rooms look cleaner. Every doorway now has the same standard size, so rooms line up better, and the odd rock
    corners at the joins are mostly fixed.

-   Gardens load *much* faster, especially large high-rank ones.

## Movement and Multiplayer

-   **Massive** improvement to bandwidth in co-op games. We're talking ~50%-60% reduction in multiplayer traffic by fixing a regression syncing hitboxes.

-   Improved network player motion. It's still not perfect, but there should be less jitter when moving, jumping, or riding platforms.

-   In IP Connection Mode, choosing join now searches your local network for existing games. You can still manually enter an IP Address.

-   One-way platforms: hold down and press jump to drop down. Let me know what this breaks.

-   Hold up or down to pose or crouch, respectively. (This is purely cosmetic lol.)

-   A paused game, like a slow map load, no longer causes disconnects.

## Economy

-   Rebirth repair costs 10,000 instead of 50,000.

-   Deluxe gems scale based on their level. Low level gems sell for fewer shards.

## Gear

-   Fixed the lock option not working on pets.

-   Fixed transparent items showing up wrong.

## Save Sync (Dreamstone)

-   QR code logins. Scan the code with your phone, log in on your device, and you're in. (You can still copy/paste keys if you prefer...?)

-   The logged-in homepage now pulls updates straight from Steam.

-   (Subscribers-only) Resocket gems on your gear. Success rates match your blacksmith level, plus the 10% bonus from a [Four-leaf Clover](https://wiki.heroesofumbra.com/en/items/four-leaf-clover).

-   (Subscribers-only) The [shop](https://dreamstone.alcuria.net/shop) now includes daily spins, which occasionally award out items and money.

-   The game handles Dreamstone rate limits better.

-   Unlinking keeps your storage and card album intact.

## Controls and UI

-   Fixed holding attack on a controller sometimes letting go of the attack.

-   Controller bindings map Cancel independently. Certain buttons can also overlap with skills (e.g., Confirm)

-   The HUD's hotkey labels switch to controller names when you use a controller. Before, saving settings reset them to keyboard keys.

-   Fixed a rare HUD crash while disconnected at low frame rates.

-   Loading is faster, and big maps run more smoothly.

# 1.5.1 & 1.5.2
## New Features

-   **Rebirth Potion** - Joining a rebirth server with a character who has never rebirthed gives you a Rebirth Potion, to quickly rebirth regardless of your character's progress.

-   **Ending teaser** - There's a new scene after the credits with a hint about where to go next.

-   **Beach islander** - The islander on the beach is always there now. Until you can rebirth, they'll tell you your next story goal.

-   **Victory banners** - Story bosses now end with a big "Boss Defeated!" title, and the Orb Garden with "Gardens Cleared!"

-   **Orb Garden results** - After beating the Medusa, everyone sees a podium ranking boss damage, kills, healing, chests opened, damage taken, biggest hit, and deaths.

-   **Silk Bandana** - A new helm in the Orb Garden loot pool.

-   **Shockwaves** - New screen distortion effects on earthquakes, boss slams, Leap landings, Rupture, Blitz,Phoenix Fist, and Rocket explosions.

-   **Kit hotkeys** - Bind a kit to Ctrl + a number key with /kit hotkey <name> <0-9> (and clear it with /kit unbind <0-9>). The modifier key can be changed with kitModifier in settings.ini.

## Orb Garden

-   Exploration progress (revealed area) is synchronized across all players.

-   The world map is replaced with a large, scrollable view of the garden while you're inside one.

-   Dead ends turn red on the minimap once explored.

-   Garden length now better scales with rank.

-   Added 37 new room layouts and repaired 14 broken rooms.

-   Gem shard chests now give more shards, scaling with rank.

-   **Garden Haggler** reworked: +1% haggle chance per 2 ranks, plus a chance (once per trader) that a failed haggle doesn't make them leave.

-   **Essence Hoarder** reworked: now +5% Orb Essence gained per rank (max rank is now 10).

## Balance

-   Crit damage bonuses (gear, Berserk orb, fountain blessing) were boosting every hit. They now only apply to crits.

-   Weapon type bonuses now multiply separately instead of stacking with mastery.

-   Daggers now benefit from weapon knowledge.

-   Stealth hits now count as skill damage.

-   Blitz: 1430% at rank 1, up to 2500% at rank 9.

-   Phoenix Fist has its own formula: 1200% at rank 1, up to 2000% at rank 9.

-   Rupture: 500% at rank 1, up to 1300% at rank 9.

-   Bomblobber has a lower proc chance and a longer cooldown (3s, was 1s).

-   Ruthless has half the EP gain chance on kills made by your summons.

-   All Brobots start their earthquakes at 60% HP.

-   Gems sell for more shards, and higher tiers sell for more.

-   Axolotl Helm costs 300 (was 400).

-   Loot stays on the ground for 2 minutes (was 1), and maps can hold more drops.

-   Monster spawn points adjusted in 17 maps.

## Interface & Quality of Life

-   Pickup notices now show what you just looted next to your total (e.g. "10 + 1,000 f"), then count it in.

-   Large numbers are shortened (10k, 4.5m, 1.2b) in damage numbers, menus, and shops.

-   Fullscreen switches instantly without a restart, F11 to toggle.

## Fixes

-   Boss enrage, Doom Floor, and wall effects never triggered on dedicated servers, and hosts got a double enrage.

-   Auto-cast summons weren't visible to other players.

-   Barriers, sanctuaries, and summons now show for everyone, including players who join or change maps later. The Yeti Boss's wind effect shows for players who enter mid-fight.

-   Platforms could disappear when hosting, or get stuck on some maps.

-   Monsters could jump to wrong positions right after changing maps.

-   Removing a gem while storage was full could delete the gem.

-   Storage never drops items when loading, even over capacity.

-   At high attack speed, gun bullets could vanish mid-flight.

-   Fixed menu text clipping on screens that aren't 16:9.

## [Dreamstone Website](https://dreamstone.alcuria.net/tools/orb-ranks)

-   [**Orb Ranks tool**](https://dreamstone.alcuria.net/tools/orb-ranks) - Slide through Orb Garden ranks to see chest odds, vendor stock, boss rewards, and difficulty.

-   **Character cards** - Download or share an image of your character with stats, gear, gems, and skills from the profile screen.

-   Gear tooltips show an item's stats without its socketed gems.

-   Fixed shop purchases wiping your shards, scraps, and essence (sorry....)

-   Fixed a crash viewing profiles of characters with speed gems.

-   Fixed inventories sometimes showing under the wrong character.

-   Website item updated for 1.5.2 gear.

# 1.5.0
## Card Albums & Blessings
* Card Albums - the monster cards you collect can be registered into a card album by using them from the menu. Once added, the monster's stats and drop rates are displayed. Progress is shared amongst all characters.
* Access the album from any storage NPC, or the /album command.
* Fountain Blessings - Duplicate cards you acquire can be dropped into the fountain in the first village to apply a 20-minute server-wide buff. 
* The fountain blessing boosts move speed, attack speed, coins, shards, crit, boss damage, elite spawn rate, card drop rate, orb garden time, and orb essence drop rate.
* The more cards you collect, the stronger this buff becomes.

## Dreamstone (Save Sync)
* Basic syncing is now free.
* There's a simple [ranking page](https://dreamstone.alcuria.net/rankings) for dreamstone-sync'd characters.

## QOL Changes
* Skill details are shown in the skills section of the menu. Damage percentages, cooldown duration, and so on, are shown now.
* Pet autofeed - Use the /autofeed command or toggle it from the settings. 
* Teleport crystals - Now allow you to teleport to any other player in your game
* More Snake attack types in the orb gardens
* Camera improvements, better lookahead so it doesn't drag behind.
* Most status effects are saved to the character profile now, so buffs aren't lost when you disconnect or stop playing.
* Improved steam deck support
* `/kit` commands to easily build and swap [loadouts](/loadouts).

## Save Stability
* Overhauled saves to be written atomically, and on the correct threads.
* The game also saves backup copies/recovery snapshots
* Dreamstone (save syncing/cloud saves) got some stability improvements as well: pending saves go thru a queue which automatically retries and persists thru game restarts.

## Balance
* Improved scaling when multiple players join games. It now decays, so the enemy's hp/attack power per player joined slowly reduces.
* Any blacksmith can repair equipment now. (Previously only the one on the summit in the snow area could.) Repair cost pre-rebirth is substantially lower.
* Orb rank can no longer drop when carrying a low ranking player.
* Money dropped into the fountain now scales by rank.
* Dropped the max fall speed, slowed down some platforms in the first few dungeons.
* Barrier no longer prevents attacks, skills from being cast. Instead, EP regen is paused while inside. It also prevents a few extra attacks from getting through.
* Plasma Rain has more range.
* Rolls on skills (for gems, gear) will now pick either a random skill from your primary tree or pick a skill based on existing learned skills (any rank) with equal chance.
* Earthquake from enemies (Brobots) has reduced range, damage reduces by distance, and now honors a proper cooldown (less spam)
* Orb garden enemy pool is smoothed out a bit, fewer spikes around rank 80 and beyond, whereas pre-80 is mostly the same.
* Angel Wings in the factory is now on the main path, so you're less likely to miss it.

## Fixes

* Packets can't impersonate other players
* Player IDs wont collide over long sessions with multiple reconnects
* Malformed packets won't crash the host (lol oops)
* /kick command needs a password (it was defaulting to an empty string double oops) and you can no longer /kick yourself
* Fewer freezes on disconnect/reconnect
* Fixed a memory leak and occasional freeze opening the world map (about 5 mb every time you opened the world map, im so sorry......)
* Gameplay is consistent on higher refresh rate monitors. No more getting destroyed by acid pools on your 144 hz displays.
* Servers no longer run ~15% slower than clients (I was destroyed by ROUNDING!!)
* Fixed shaders not compiling on certain architectures (now you can see elite mobs properly)
* Fixed an "Unable to start JVM" error for one person at least. The game will fallback to DirectX if there are any issues with OpenGL. You can force DirectX by adding "angle" (without quotes) to the launch args.
* Corrected physics on icy slopes
* Prevent Money Finder prestige perk from also giving the Item Finder perk (Item Finder did nothing)
* Improved status effect syncing (poison and other bleed type status effects can now kill enemies, enemies won't randomly despawn or spawn with status effects)

# 1.4.0
## Save Synchronization
Players can synchronize save data across devices, unlock additional game features, and support independent game development with [dreamstone](/dreamstone).
## Game Server Creation
* Players can create their own servers. Select "Start Multiplayer" from the character select screen and share the 4-letter code with friends to join you.
* You can share your games to the Alcuria Games discord with the `/share` chat command. 
* This is cross-platform. (Play with friends on Android/iOS!)
* Consequently, steam networking has been killed.
## Other Features
* Overhaul all the game libraries
	* Upgrade from Java 8 to Java 16
	* Upgrade desktop from LWJGL2 to LWJGL3
  * Update controller library (xbox confirmed okay, but let me know if your controller is weird and I'll fix it)
  * Remove OUYA support (RIP...)
* Launch on Android and iOS (Soon for real!)
* Add multicast 
	* CSPD over 100 has a chance to cast multiple copies of certain magic-based skills.
  * At 200 CSPD, you're guaranteed 2 casts, 350 CSPD you're guaranteed 3 casts with a 50% chance for a 4th, etc.
* Add support for refresh rates other than 60fps
* Add camera smoothing
* Extra [Black Keys](/items/black-key) can be sold after defeating the Master for Flips.
* Adjust Rebirth Mode enemies to be slightly more difficult.
* Orb Gardens spawn faster at earlier ranks. (Below Rank 100.)
## Minor tweaks
* Bump quest item drop rate from 20% to 25%
* Throttle game saves when repeatedly opening/closing the menu
* Correctly render skill hotkeys on mobile
* Adjust network player interpolation: other players' jumps should feel less jittery. (Still have work to do here.)
* Crashes now show a shareable error screen instead of silently failing
	* Please contact me if you discover anything!
* Redo moving platform network sync
* Shrink game filesize by about 50%!
  * Other tweaks!
## Skill Changes
* Leap has a visual effect
## Orb Changes
* Orb of Strike now has a chance to auto-cast strike when attacking
* Orb of Weapon Toss is nerfed by 50%
## Bugfixes
* Invalid items no longer load from player data
* Fix missing hair for male hair 10 during cast
* Fix stretching sprites when a character blinks during a cutscene's pose change 
* Fixed an issue where failing to add gems to gear no longer made the gear repairable
  
# 1.3.11
* Add back missing platforms on Onyx Keep boss map
* Change Summons so their time depletes faster in water
* Fix issues updating characters from ancient save versions (pre-1.2.0)
* Fix a visual issue with the max level of deluxe gems.
* Change internal representation of currencies, display them all in the menu.
   * Note this imposes some currency caps for the health of the game: 999m flips, 9k shards, 999 scraps, 999 essence.
* Include a new secret costume in the Orb Garden bonus boss gem vendor. 
* Add [aspd modifiers](/mechanics/weapon-modifiers) to weapon types
   * In practice this means more aspd is needed to cap swing speed for non-daggers
* Add [mastery multipliers](/mechanics/weapon-modifiers) to weapon types
   * This means certain weapon types get percentage damage boosts. 
* Fix a bug where position updates weren't sent to the server when the main menu was open
* Fix the yeti skips for real
* Refactor skills and hotkeys to be player-specific, instead of static.
   * This fixes an issue where creating a character wipes your previous characters' skills
* Include a new beach area
   * New enemy: [Jellyfish](/monsters/jellyfish)
   * New items, simple quest.
* Orb changes
   * Orb of Blitz now consumes all EP, dealing boosted damage per extra EP spent
* Correct an off-by-one error when calculating the primary skill tree
* Add blinking animation to characters 
* Hide exp needed at level 99.
* Warrior skill changes
  * Cyclone slightly nerfed (-15% damage)
  * Earthquake damage slightly boosted (roughly +30%)
  * Blitz rank scaling slightly reduced (rank 9 damage is equivalent)

# 1.3.10
* Allow skills to be cast while Leap is active
* Auto-scroll long descriptions in inventory/upgrade menus
* Correct aspd health scaling oversight for Leech
   * This nerfs the healing received at extremely high attack speeds, to accommodate the aspd refactor done as part of 1.3.0
* Add versioning to created items/players
   * This has no player impact, but allows the game to support things like seasonal content in the future
* Correct an oversight that prevented Master from using one of his skills.
* Decay success rate of Deluxe Gems by 2% per rank, down to a minimum of 1% success rate
   * This makes leveling your blacksmith relevant again!

# 1.3.9
* Add a new item, [Garden Tranquility](/items/garden-tranquility), which adds 4 minutes to the current garden run. Find it from the Orb Garden
* Implement a new `/what` command which tells you any missing steps needed to complete rebirth
* Swap the "Dungeons Completed" data on save profiles to use local player data, instead of the server slot data.
* Add a missing key when using [Essence Node](/items/essence-node).
* Change Master minion spawn rate from 60s to 30s
* Disable autoscrolling on Android

# 1.3.8
* Fix a crash rejoining games

# 1.3.7
* Fix a crash when entering certain Orb Gardens
* Allow Orb Garden entrances to spawn on more tile types
* Sync bonuses immediately after beating the boss
   * This should prevent a race condition in which you beat the boss and get sent out before the next server update
* Store bosses defeated in player data
* Rewrite Android touch conversion to work a little nicer on wider devices
   * If things still feel off there's a new command `/debugtouch` to debug this if you're on Android.

# 1.3.6
* Fix a crash when loading the game on android or opening storage
* Reduce the shard cost of all orb garden npcs by ~15-20%
* Cut the cost of [Tome of Gardens](/items/tome-of-gardens)  roughly in half.
* Extend collisions past the top of the map
* Fix a crash changing to non-English locales
* Lower the sell value of Tier2/3 gear
* Clean up upgrading, hopefully no more slots vanishing
* Fix [Slash Commands](/mechanics/slash-commands) to send chat messages

# 1.3.5
* Prevent an occasional crash with overspawning enemies in gardens.
* Handle transforming gear better, so item attributes aren't sometimes lost.
* Swap some confusing text on upgrading orbs
* Scale back stats on the randomized gear a bit.

# 1.3.4
* Persist map seeds to enable saving bonus data
* Adjust [Tome of Gardens](/items/tome-of-gardens) to gradually decay in success rate. Past rank 100 it can't be used to raise orb ranks.
  * This is to encourage running gardens instead of farming items to reach higher orb/prestige levels.
* Require all bosses/cutscenes to be watched before a character can rebirth.

# 1.3.3
* Prevent a softlock when attempting to upgrade gems with no upgradable attributes
* Persist companion egg lock state when summoning/dismissing companions.
* Fix another issue with seconds played copying to other save slots
* Allow moving by page in the storage menu with left/right keys.
* Reduce the variance in orb garden sizes and bump down the size scaling based on orb rank slightly.
* Force equipment drops to 9 slots and scale random stat rolls based on orb rank. (Rebirth-mode only.)
* Fix a longstanding bug with collisions where sometimes enemies would get hit multiple times when they shouldn't.
	* Related, the Weapon Toss collision is a lot better. It hits a max of two times more consistently.
  * This technically nerfs builds that rely on certain skills like fireball, against bosses. I may revisit certain damage formulas in the future -- let me know what you think.

# 1.3.2
* Added jump gems for armor + accessories.
* Rebalanced Summoner a bit
  * Storm damage scaled back a bit
  * Offensive summon fireball damage reduced
* Drops that fall off a map/land in lava automatically respawn above the player (experimental)
* Fixed bugs as a result of the storage revamp
  * Wrong character slot would reload opening storage
  * Adding gems to gear got weird sometimes
  
# 1.3.1
* Merge with the obsolete android branch
  * This adds back the CashmereCat cap and jump frames from 1.2.9.
* More robust save data/storage tweaks
* Orb of Weapon Toss makes weapon toss spammable
* Fix Medusa poison damage formula from going negative at lower levels
* Boost the max number of chests in Gardens.

# 1.3.0
## New Dungeon: Onyx Keep
* The [Onyx Keep](/dungeons/onyx-keep) is a new dungeon intended for rebirth players.
* It requires a consumable item found somewhere in the [Orb Gardens](/dungeons/orb-gardens)

## New Skill Tree: Summoner
* Summon creatures to aid in combat and provide helpful auras to allies in battle.
* View the [Summoner](/skills/summoner) to learn more.

## Prestige Levels
* Upon completing a rebirth playthrough, you may rebirth again, exchanging any [Orb Ranks](/stats/orb-rank) for permanent skills.
* Learning these skills increases your [Prestige Level](/stats/prestige-level).

## Orb Garden Improvements
* Significantly revamped the [Orb Gardens](/dungeons/orb-gardens) progression
	* Maze size increases and monster changes are more gradual
  * Tweaked medusa/snake exp.
* Added several new chunk variants (more map variety).
* Orb rank is deducted when you first enter the garden, not when you run out of time. 
* New vendor with a unique bartering system to obtain rare items.
* Mystery gems acquired in gardens now have tiers.
  * Higher tiered gems have higher max levels and slightly better stats.
  * Higher ranking gardens will drop higher tiered gems.
* Additional tiers of equipment can be unlocked by reaching higher leveled ranks
* Added a gem shard trader in the boss room.
* Included map variants: Purgatory, Fields, and more.
* Fixed a bug where only up to 30 chests would spawn in the gardens.
* Fixed a bug where some mazes would be unsolveable. (oops teehee)


## Orb Leveling Changes
* Cards cannot be sold for essence
* Orbs destroyed will give essence equal to their level
* The full amount must be paid upfront to level an orb, instead of 1 essence at a time. (This makes it easier to see at a glance if you have enough essence to level up an orb.)

## Balancing Changes
* The exp curve got an overhaul. 
	* Every level takes a flat 20% more exp (rebirth and normal). 
  * Rebirth compounded exp needed per rank reduced from +30% to +25%.
* Attack speed is nerfed slightly
  * Dagger mastery now gives attack speed instead of damage
  * This is primarily to balance swords vs daggers, and keep the playstyles distinct. Attack speed in general is very powerful and easy to max. These changes should require a bit more specialization.
* Crit past 100 gives a chance to deal Perfect Critical hits.
  * These have a new animation/sound effect and deal boosted damage.

## Other Features and Additions
* Items can be locked to prevent accidental selling/dropping.
* Added many more [Orbs](item-types/orb)
* Rare items now have an aura/ping sound that plays when they're dropped
* Summoned companions no longer need to be resummoned upon exiting/reloading a character.
* Chests sparkle ✨
* Many effect animations got a bit larger: impact/jump/cast
* Many drop icons have been updated
* Players can send emoticons to other players via [Slash Commands](slash-commands).

## Bugfixes
* Weapon mastery wasn't working correctly with endure.
* Stat points no longer go crazy with multiple rebirths.
* Unopened gates no longer automatically open when relaunching the client.
* Storage items no longer duplicate in specific circumstances.
* Generating new mystery gear/gems now checks if you have enough inventory space, to prevent possibly losing gear.

# 1.2.0
[Steam Update](https://store.steampowered.com/news/app/645380/view/2082293429517118669)
* New skill tree: Ranged
* New environment: Sunglade Highlands
* Stackable items
* Dramatically reduced load times
* New HP% and Crit Damage% attributes on some gear/gems
* More performant minimaps, colorized world map
* Polish platforms, add bird effect to the beach

# 1.1.26
* Initial steam release

# Alex Horror Mod — Command Event Guide

Use this guide to test events, film scenes, and surprise friends on a multiplayer server.

> **Spoilers:** this page describes almost everything Alex can do. If you want to be surprised, play first and come back later.

> **Important:** almost every command in this guide is an **operator/admin command** (permission level 2). Enable cheats in a single-player world, or give yourself operator status on a server. The few that anyone can use are listed under [Commands for every player](#commands-for-every-player).

**Jump to:** [Player scares](#direct-player-scares) · [Caves and mining](#cave-and-mining-events) · [Water and boats](#water-and-boats) · [Sky and night](#big-nights-and-the-sky) · [Slasher Alex](#slasher-alex-and-the-hunting-party) · [Bases and signs](#bases-doors-signs-and-world-changes) · [Orders and her curse](#her-orders-her-curse-and-gifts) · [Other mods](#entity-and-integration-commands) · [Troubleshooting](#cleanup-and-troubleshooting)

## Before you start

### Triggering an event for someone else

Most event commands can target another online player. For example, to put Alex behind a player called `Joe123`, run:

```mcfunction
/testbehindyou Joe123
```

Without a player name, the event happens to you.

### Why a forced event can fail

“Force” means “try now,” not “make it happen in an impossible place.” Some events still need the right setup. Common requirements are:

- A loaded, safe place to spawn an entity (solid ground, headroom, and often a position outside the player’s view).
- The correct setting: cave, bed, door, ladder/scaffolding, or Overworld, depending on the event.
- A living, non-spectator target; some events also reject Creative mode.
- Required content: a saved voice clip, chat history, an optional integration mod, a Herobrine entity, or a valid structure.

If Minecraft reports `NO_VALID_SPAWN`, clear space around the target and retry.

### Recommended filming setup

1. Use Survival or Adventure mode unless the event says otherwise.
2. Keep the target in a loaded area with room behind and around them.
3. For a reveal, have the player look away before running the command. Several events intentionally require an off-screen spawn.
4. For natural gameplay, leave Director silence off. For controlled takes, use `/alex director silent on` to stop other Director events interrupting the scene.
5. Run `/alex director silent off` when finished.

### Turning an event off

Add its name to `disabled_events` in the common config. The config file lists every event name and what it does.

```toml
[events]
disabled_events = ["NECK_SNAP", "SKY_TELEPORT"]
```

Test commands can still start an event you turned off.

## The mod’s event language

The mod uses these terms:

| Term | Plain meaning |
| --- | --- |
| **Hint** | A subtle sign that Alex may be nearby. |
| **Pressure** | A stronger, paranoia-building scare. |
| **Manifestation** | A direct appearance or major reveal. |
| **Mimic** | A false player/doppelganger using a real player’s name, skin, or equipment. |
| **EventDirector** | The system that normally picks when events happen and stops them from repeating too obviously. |
| **Creator Showcase** | A setting that tries to show a player events they have not seen yet. |
| **Integration** | An optional event that reacts to another installed mod. |

Alex works best as slow-burn psychological horror. Use commands to test or film a scene, then leave space between major events.

### Creator Showcase mode

**Creator Showcase is on by default.** It records the scheduled events each player has seen and prefers the ones they have not seen yet. Seen events can still repeat. To go back to normal event selection, turn it off in the common config:

```toml
[creator_showcase]
enabled = false
```

Creator Showcase keeps safety checks, cooldowns, and location requirements. It cannot start a cave event outside a suitable cave. The world saves each player's progress.

---

## Fast-start: reliable showcase events

| Goal | Command | What to do next |
| --- | --- | --- |
| Put an Alex behind the player | `/testbehindyou` | Walk forward, then turn around. |
| Put an unseen animal watcher nearby | `/teststaringcat` | Look around slowly. |
| Create a sign | `/testsign look_behind` | Read the sign; follow its instruction. |
| Set up a sleep reveal | `/testsheswatching 10` | Get into bed within 10 seconds. |
| Send the player into the sky | `/skyteleport` | Let the fall play out; it is designed to return them safely. |
| Start the Moog City sequence | `/alex moogcity trigger` | Let the timed music and visual cues run uninterrupted. |
| Start a chase | `/alex director test slasher_alex` | Turn around, look at her, then run. |
| Bring the giant Alex | `/alex director test alex_looks_down` | Stand outside at night and look at the horizon. |
| Wake up in her house | `/testcavehouse` | Stand in a big cave first. |

---

## Direct player scares

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/testbehindyou [player]` | Spawns Alex behind the target for a turn-around reveal. | Needs a valid grounded spawn with headroom behind the player. `/resetbehindchance` resets this event family’s natural chance for the command runner. |
| `/testrightbehindyou [player]` | Triggers the more immediate “right behind you” version. | Give the target space behind them and keep their camera facing away from it. |
| `/testlightning [player]` | Forces Alex’s lightning-strike scare. | Needs the controller’s valid world/target conditions. Best outdoors with an open sky for a readable shot. |
| `/testbolt [player]` | Arms a turn-around Alex test, rather than spawning her immediately. | After running it, turn roughly 110° or more from the current facing direction. The command prints the starting yaw. |
| `/testclimbbolt [player]` | Arms an Alex reveal during a climb transition. | Use a ladder or scaffolding route that leads to a new landing. Check `/testclimbbolt status`; cancel with `/testclimbbolt cancel [player]`. It rejects dead, spectator, and Creative targets. |
| `/testnecksnap [player]` | Triggers the Neck Snap scare. | Requires the controller to find a valid target/setup. Use a normal survival-style play space. |
| `/testinvisiblepush [player]` | Forces an unseen shove. | Give the player safe room in the direction they may move; do not stage it next to fatal drops. |
| `/testfootstepsbehind [player]` | Plays the footsteps-behind pressure event. | The player should be moving through a quiet area; headphones make the effect clearer. `/testfootstepsbehind blip\|rush\|stalk` plays one kind of footsteps on yourself. |
| `/testtheyarewatching [player]` | Tier-2 “They’re All Watching”: nearby vanilla entities begin tracking nearest players. | Nearby mobs make the change visible. |
| `/testtheyarewatching tier3 [player]` | Tier-3 version of the same watching event. | Use a populated but safe area so the coordinated attention reads on camera. |
| `/testsheswatching [wait_seconds] [player]` | Arms a sleep-triggered Alex scene; default wait is 180 seconds, allowed range is 10–600. | The target must be alive, not spectator, then start sleeping before the timer expires. The bed needs a loaded, visible, safe nearby spawn position. |
| `/skyteleport [player]` | Starts the sky-fall scare. | **Overworld only**; a player already in this event cannot start it again. `/skyteleport cancel [player]` returns them to safety; `/skyteleport stats` shows active falls. |
| `/testblindbolt [player]` | Blinds the player for six seconds, then Alex sprints at them out of the dark. | Needs a clear run straight ahead. In normal play it can happen whenever something blinds you. |
| `/testmobalert [player]` | One or two far-away monsters notice the player and come for them. | Needs monsters nearby. It refuses when the player is already hurt or in danger. |
| `/alex director test head_turn [player]` | Alex stands with her back to you. Get close and her head snaps all the way round, then she runs at you. | She appears out of view, 13 to 22 blocks away, so turn round to find her. She takes 2 hearts and never kills. `/alex director test head_turn creep` is the rare version: her head only turns while you are not looking. |
| `/alex director test hi_from_above [player]` | You hear "hi" from just above you. Look up. | Stand still under trees, in a cave, or anywhere with a ceiling she can hang from. She brings the Man From the Fog or The One Who Watches if one of those mods is installed. Look away and they are gone. |
| `/alex director test dont_look_away [player]` | An Alex with one green eye and one white eye stands behind you, beside a sign: `dont look away`. | Needs open floor 4 to 6 blocks behind you. Keep looking at her for about a minute, whatever you hear. Friends can take turns. If everyone looks away too long, she takes your eye until sunrise. |

## Cave and mining events

Caves are intentionally a first-class Alex setting. Build a real cave/tunnel rather than a brightly lit box: several events need cave geometry or a concealed spawn anchor.

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/testghostmining [player]` | Creates ghost-mining activity. | Adapts its presentation for tunnels versus open caves. A cave/mining setting gives the strongest result. |
| `/testmirroredmining [player]` | A second miner copies every block you mine. | Start mining within 5 seconds. It ends after 5 seconds without mining. |
| `/testcavefind [player]` | Spawns Cave Find Alex at a suitable nearby anchor. | The target must be alive and the controller must find a valid spawn. Use an actual cave with room for an entity. |
| `/testcavehouse [player]` | You wake up in a small sealed house inside a cave wall, with her sign in front of you. | Stand in or near a big cave (within 64 blocks). It tells you why when it refuses. In normal play this happens when you die underground, and you keep your items. |
| `/testcrawlingtunnel [player]` | Alex crawls toward you down a low mining tunnel. | Use a one-block-high tunnel. |
| `/testtunnelpassby [player]` | Alex runs across the exit of a cramped tunnel. | Stand in a tunnel with one obvious opening. |
| `/testcavesilhouette [player]` | Alex stands at the end of a cave, then backs away into the dark. | Needs a long, open line of sight. |
| `/teststairwaypeek [player]` | Alex's head peeks round the exit at the top of your mine stairs. | Stand on a dug staircase and face up it. The exit must be at least 4 blocks higher and within 32 blocks. |
| `/teststripminingtrap [player]` | Your strip mine becomes a trap you have to escape. | Needs **Cave Dweller** or **The Anomaly**. Survival or Adventure, deep in an Overworld strip mine. It also needs a second player: use `/teststripminingtrap solo` when you are alone, and `/teststripminingtrap status` to inspect it. |
| `/deformedalex sighting` | Deformed Alex stands far away in a dark spot. | Runs on yourself. Stand still in a dark cave. |
| `/deformedalex reach` | Deformed Alex reaches for you from behind. | Runs on yourself. Needs floor 3.5 to 5 blocks behind you and 4 blocks of headroom. |
| `/testcavecry start [player]` | Starts the multi-phase Cave Crying scene. | **Overworld, alive player, in a cave, and a valid cave anchor** are required. It is deliberately not a generic sound effect. |
| `/testcavecry status [player]` | Shows the Cave Crying scene state and diagnostics. | Run this after a refusal to see the active/setup state. |
| `/testcavecry stop [player]` | Stops an active Cave Crying scene. | Only works while that player has an active cave-cry scene. |

## Watching entities and Mimics

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/teststaring [player]` | Spawns either a staring chicken or white-eyed cat. | Finds a valid position outside the target’s field of view. Look away first and give it reachable ground. |
| `/teststaringcat [player]` | Spawns the white-eyed cat version. | Same off-screen safe-spawn requirement. |
| `/teststaringchicken [player]` | Spawns the staring chicken version. | Same off-screen safe-spawn requirement. |
| `/testfakeplayer [player]` | Spawns a Fake Player Mimic. | Requires saved player data to mimic and a valid nearby spawn. On a fresh world/server, let players join and play first so there is identity data to borrow. |
| `/teststalker [player]` | Spawns a hiding Fake Player Stalker. | Needs a suitable nearby cover/spawn location. Let the target explore instead of looking directly at the spawn point. |
| `/testherobrecow [player]` | Places a Herobrine Cow in a nearby cow farm. | Requires a valid nearby cow-farm setup. Build the farm before filming. |
| `/testhauntedgolem [player]` | Spawns a haunted iron golem. | Needs a valid spawn location near the target. Use a village or open base area for context. |
| `/testlogplayer [player]` | A player-shaped figure made of logs stands among the trees. | Use a forest. |
| `/testwindowpeek [player]` | Alex peeks at you from the side of a window. | Stand inside a house with a window. |
| `/humanoiddog` | A player-shaped dog, cat or horse charges at you out of the trees. | Runs on yourself, in a forest. |
| `/returnedpet` | Your last dead pet comes back with white eyes. Only you can see it. | Needs a tamed pet of yours that died. |
| `/alexcatpunish start [player]` | What happens to someone who kills one of Alex's staring cats: she takes them away. | Needs **The Lost Cities** or **The Deep Void**. `/alexcatpunish release [player]` brings them back, `/alexcatpunish status [player]` shows their stay, and `/alexcatpunish resetstrikes [player]` forgets the kills. |

## Bases, doors, signs, and world changes

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/testdoorknock [player]` | Starts the door-knocking sequence. | Requires a valid door and works best at a small house.<br>1. Hear the knock; go outside to check.<br>2. Go back inside and close the door; a few seconds later, pounding starts.<br>3. On the third return, open the door and check outside. Return inside and turn around: if other players are inside, you see their doppelgangers, but they cannot see them. |
| `/testabandonedbase [player]` | Haunts the area around the player with soul fire, a “LEAVE NOW” sign, and player skulls. | This edits the world around the target. Use a backed-up test base or a disposable recording world. The debug command can be run repeatedly. |
| `/testmassivenull [player]` | Starts the Massive Null scene. | After starting it, keep walking and then turn around. Use `/testmassivenull status [player]` to inspect it and `/testmassivenull stop [player]` to end it. |
| `/alexlavapit start [player]` | A deep pit opens behind you, with Alex and Herobrine standing on glass over lava. | Needs fairly flat, dry land 70 to 110 blocks behind you, and it stays in the world, so use a test world. Watch them from the edge, then look away. The hole they leave drops into a maze where Deformed Alex hunts you. `/alexlavapit reveal [player]` skips to the hole, `/alexlavapit guide [player]` makes Alex lead you out, `/alexlavapit status [player]` shows the phase, and `/alexlavapit cancel [player]` forgets the scene. |
| `/testcreepingforest [player]` | The forest near your home moves closer. | Overworld, with a forest near your bed and open natural ground in between. It really grows trees. |
| `/teststructurethrow [player]` | Alex lifts the building you are facing and throws it at you. | Face a generated structure 16 to 55 blocks away. Player-made builds and Lost Cities buildings don't count. **It kills everyone near the impact.** To test the greed version, stand inside a structure, run `/teststructurethrow greed`, walk away, then look back at it. |
| `/alexinvitationtrail start [player]` | Signs with coordinates lead you to a hidden place. | `/alexinvitationtrail status\|reveal\|expire\|payoff [player]` moves it along for filming. |
| `/alexhomereplica start [player]` | A haunted copy of your house appears in the sky. | Needs a home it can recognize. `/alexhomereplica claimhere [player]` marks one, `/alexhomereplica status [player]` inspects it, and `/alexhomereplica cleanup [player]` removes the copy. |
| `/alex missingitem trigger [player] [delaySeconds]` | One of your favorite items goes missing, then comes back. | `/alex missingitem triggerheld [player]` takes the item in hand. `/alex missingitem status\|return\|cancel [player]` manages it. |
| `/alex bedoccupied trigger [player]` | You are told your own bed is occupied, and you can't sleep in it tonight. | Night only. `/alex bedoccupied status\|clear [player]` manages it, and `/alex bedoccupied pressure set <value>` sets its pressure from 0 to 10. |
| `/alexphoto capture` | Secretly takes a photo of you. | Hold still. Then use `/alexphoto give` for a frame, or look at a wall and use `/alexphoto place` to hang the photo. |
| `/livedinhouse spawn` | Puts the resident inside the nearest Lived-in House. | Stand near one. `/livedinhouse spawn night` puts him at the window, `/livedinhouse status` inspects the house, and `/livedinhouse reset` starts it over. |
| `/testoldworld go [player]` | Sends the player to the Old World, Alex's own dimension. | `/testoldworld home [player]` brings them back to their bed, or to the world spawn. |
| `/testsign look_behind [player]` | Spawns one selected Alex sign behind the target. | Needs a valid sign placement. Look away and leave a block surface/space behind the target. Replace `look_behind` with any type listed below. |

### Sign types

| Type | Intended message/feature |
| --- | --- |
| `chat_response` | Simulates Alex listening and replying to chat; the command bypasses only the normal cooldown. It may need chat history and uses the live listening policy. |
| `fourth_wall` | A “this is not a game” style message. |
| `watching` | Personal “I can see you” message. |
| `identity` | Identity-crisis wording using the player’s name. |
| `turn_around` | Tells the player to turn around. |
| `look_behind` | Asks the player to look behind; staring at it can create a follow-up. |
| `death` | Fake-death message. |
| `help` | Help-request message. |
| `location` | References the player’s coordinates. |
| `cave` | Predictive cave warning. |
| `cave_entrance` | Puts a warning at the entrance of a cave you can see, 10 to 28 blocks away. Runs on yourself. |
| `cave_noise` | "Cave noise." Read it up close. Runs on yourself. |
| `crafting` | Comments on crafting. |
| `inventory` | References the player’s items. |

Use `/testsign` with no type to print the in-game sign command help. `/chatinfo [player]` shows how much chat is stored; `/clearchathistory` clears the runner’s history.

## Alex sightings, music, rain, and Director tests

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/alexspot trigger [player]` | Forces a random standalone Alex sighting. | Needs a valid scene/spawn. |
| `/alexspot trigger creeping\|stalking\|lurking [player]` | Forces that specific sighting style. | Use the named style for repeatable takes; keeping the target unaware of the spawn makes it read best. |
| `/alexspot enabled on\|off` | Enables or disables autonomous standalone sightings. | Persists as the controller’s runtime setting. |
| `/alexspot rarity common\|uncommon\|rare` | Sets natural sighting frequency. | Use `rare` for normal horror pacing; `common` is useful only for testing. `/alexspot status` shows day/night chances. |
| `/alex moogcity trigger [player]` | Starts the timed Moog City Event. | This is a long-form private sequence; do not cut away. It reserves the target’s Director slot, suppresses ordinary music, and includes timed client effects. `/alex moogcity stop [player]` ends it; `status` reports it. |
| `/alex director test alex_theme_rain [player]` | Tests the natural Alex-theme rain event. | Can reject when its audio gate or rain setup is unavailable. Leave the audio on. |
| `/alex director test alex_distant_glimpse [player]` | Tests the natural distant Alex glimpse. | Needs the event’s valid sighting/spawn setup. |
| `/alex director test tree_peek [player]` | Tests the Stalker tree-peek event. | A wooded outdoor area is the practical staging choice. |
| `/alex director test leafless_hard_cut [player]` | Tests the Leafless hard-cut event. | Requires its own natural setup; see integrations below if using Leafless Grove content. |
## Big nights and the sky

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/alex director test moon_eyes_night [player]` | The moon opens its eyes. Every mob stops and stares at it until morning. | Run it at night. Nobody can sleep, and everyone in the Overworld gets a sign. |
| `/testhourofruin` | Midnight of a Moon Eyes night: for two minutes Alex kills everything under the open sky. | Start Moon Eyes first, at night. **Players outside die too**, unless they are in Creative, so stand under a roof. `/testhourofruin warning` plays the 30 seconds of bells first. |
| `/alex director test alex_looks_down [player]` | A giant Alex rises behind the land, picks you up and flicks you away. | Best at night, outside or under a thin roof. You land hundreds of blocks away on half a heart. `/alex director test alex_looks_down tonight` plays the whole night: no sleep, no moon, and her footsteps getting closer. |
| `/alex director test alex_entrance` | "come outside." stays on your screen until you stand under open sky. Then she arrives. | Runs on yourself. **It ends with your death.** `/alex director test alex_entrance now` skips the call. In normal play it is only for players who dare her far too often. |
| `/alex director test show_yourself` | A cave sound plays, and she is floating in the sky behind you. | Runs on yourself, under open sky. In normal play, ask her to show herself three times. |

## Slasher Alex and the Hunting Party

These run on yourself, except the first one, which can target a player.

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/alex director test slasher_alex [player]` | Alex waits behind you with an axe. Look at her and the chase starts. | Best in a forest. It lasts as long as her song, 78 seconds. She chops through wood, but stone stops her. |
| `/alex director test slasher_alex warnings` | What you hear and see in the days before she comes: distant sharpening, and axe marks on trees. | Be near trees, and look behind you. |
| `/alex director test slasher_alex lure` | She stands at the edge of the nearest forest, watching you. | Stand in the open with a forest edge in sight, 28 to 60 blocks away. |
| `/alex director test slasher_alex hunting_party` | The same chase, and other mods' monsters join it one at a time. | Needs at least one of **The Anomaly**, **The Midnight Lurker**, **The Knocker** or **The Man From the Fog**. |

## Water and boats

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/alex director test boat_knock [player]` | Something knocks on your boat from under the water. | Steer a boat on ocean water at least 3 blocks deep. |
| `/alex director test boat_weight [player]` | A splash behind you, and the boat slows as if someone climbed in. | Same water. |
| `/alex director test boat_passenger [player]` | Alex is sitting in the seat behind you. | Same water, alone in a normal boat, not a chest boat. Look away and she is gone. |
| `/alex director test sea_walk [player]` | Alex walks across the sea to your boat and breaks it. | Same water, not a chest boat. Look to your sides. |
| `/alex director test drowned_shore [player]` | A campfire burns on a small island that was not there, and someone with your skin sits by it. | In a normal boat, with open sea to your side. The island stays in the world. |
| `/alex director test water_parting [player]` | Alex raises her arms and the water opens into a path you can walk. | Overworld. Stand on land facing a river or the sea. The water comes back afterward. |
| `/alex director test ice_ceiling [player]` | Alex stands on the water above you and freezes it so you can't come up. | Swim 1 to 3 blocks under open water, without water breathing. She lets go at two hearts. |

## Her orders, her curse and gifts

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/testthreenights 1` | On each of a world's first three nights, a sign at dusk gives everyone one order. | Use `1`, `2` or `3` to choose the night. It changes the world's time to dusk. `/testthreenights status` shows which night it is and who broke what. |
| `/testmidnightgrove invite [player]` | A sign asks you to meet them in a leafless grove at midnight. | Overworld. Walk into the grove, then use `/testmidnightgrove meet [player]` to start the meeting without waiting. `/testmidnightgrove status [player]` shows where it is. |
| `/alexmalediction give` | Casts her curse on you: bad luck that milk and death don't remove. | Not in Creative. `/alexmalediction give <cause> [player]` picks the reason: `defiance`, `slaughter` or `her_creature`. |
| `/alexmalediction misfortune [player]` | Gets the next piece of bad luck ready. | It lands on the next moment worth ruining, such as mining an ore. |
| `/alexmalediction clear [player]` | Lifts the curse. | `/alexmalediction forgive [player]` also forgets the grudge, and `/alexmalediction status [player]` shows both. |
| `/alexmalediction on\|off` | Turns the curse on or off for every world. | You don't need cheats for this in your own single-player world. |
| `/alex director test alex_gift [player]` | Drops a poppy in front of you, and Alex comes to take it. | In normal play, drop a flower or diamonds by one of her signs. |
| `/alex director test alex_lightning [player]` | Her lightning kills the nearest creature. | Needs a creature within 16 blocks. **It can hit your pets**, so keep them away. In normal play this is how she protects players she likes. |
| `/deathsavereset` | Alex can save you from death twice again. | Runs on yourself. In normal play she saves you when you would lose good gear. |

### Director controls

`/alex director status` includes `showcaseSeen`, the number of scheduled EventTypes already recorded for that player.

- `/alex director status [player]` — prints pacing/status information for a player.
- `/alex director autonomous on|off|status` — toggles automatic controller triggers.
- `/alex director silent on|off` or `/alex director silent <seconds>` — suppresses Director events for controlled filming; 1–3600 seconds.
- `/alex director debug on|off` — turns Director diagnostics on or off.

## Entity and integration commands

| Command | What it does | Requirements and useful details |
| --- | --- | --- |
| `/spawnalex` | Publicly spawns a basic Alex at the command source. | `/spawnalex flint` gives her flint and steel; `/spawnalex egg` gives her a zombie spawn egg. This is a direct entity spawn, not a paced scare. |
| `/alexsummonhorror [player]` | Alex appears at a distance holding a spawn egg, then a random horror appears near the target. | This event uses monsters from the **Intense Horror** mod, so that mod must be installed. It works best above ground with open sky and a clear view. From console/no player target, it selects an online player. |
| `/alexpoppy [radius]` | Spawns Poppy Alex near a Herobrine. | Requires the Herobrine mod and a nearby recognized Herobrine entity; radius is 4–128, default 64. |
| `/alexstalker [radius]` | Spawns Stalker Alex near a Herobrine. | Same Herobrine integration requirements. |
| `/testdarkalex` | Spawns a static Dark Alex in front of the runner for texture checks. | Player-only visual test, not a scare. |
| `/testalexcompare` | Spawns normal and dark Alex side-by-side for texture comparison. | Player-only visual test. |
| `/testspirits [player]` | Triggers the Whispering Spirits circle. | **Whispering Spirits mod must be installed** and the target must be in a valid open area. |
| `/testleaflessgrovelightning [player]` | Strikes treetops in a Leafless Grove. | The target must be inside a Leafless Grove structure with found log-column treetops. |
| `/testanomalybridge [radius] [player]` | Attempts an Anomaly dark scene within radius 4–128 (default 56). | Uses natural checks. `/testanomalybridge force [radius] [player]` requests the forced variant, but the integration still needs usable world data. |
| `/testanomalyrunwarning [player]` | Alex warns you to run, then the Anomaly chases you. | Needs **The Anomaly**. `/testanomalyrunwarning status\|stop` manages it. |
| `/testanomalytreepeek [player]` | A dark Alex and an Anomaly shadow peek at you from behind a tree. | Needs **The Anomaly** and trees. `/testanomalytreepeek status\|stop` manages it. |
| `/testanomalyvoidstairway [player]` | A staircase leads down toward the void. Look into the hole at the bottom. | Needs **The Anomaly**. `/testanomalyvoidstairway status\|stop` manages it. |
| `/alex director test camera_stare [player]` | Alex stares into your security camera. Only the camera shows her. | Needs **SecurityCraft**. Run the command, then look through a camera. |
| `/alex director test cameras_off [player]` | She turns your cameras off one by one, getting closer to you. | Needs **SecurityCraft** and a few cameras you have already looked through. Find her on one, look away, then look back. |
| `/testalexthrow [player]` | Alex holds the Goat Man helpless in the air, then throws it at you. | Overworld, with open ground ahead of you. Without the **Goatman** mod she holds a chicken. Walk closer or stare. |
| `/testherobrinestandoff [player]` | Alex and Herobrine face each other ahead of you. | Overworld, with about 14 blocks of open ground ahead. They wait until you look. Come within 7 blocks and it ends early. |
| `/testtwilightinvite [player]` | A portal opens, Alex offers you a poppy, and a circle of Nulls closes in. | Needs **The Twilight Forest** and flat ground ahead. **Go through the portal or you are kicked from the server.** |
| `/testfavoritetaken [player]` | Alex takes the animal or villager you are looking at into the Twilight Forest. | Needs **The Twilight Forest**. Monsters don't count. To get it back, kill the Hydra it is kept beside. `/alexfavorite [player]` shows your favorite mobs and where a taken one is. |
| `/testfromthecavesbillysleep [player]` | Alex comes to your bed. If you wake up while she is there, the Pale Demon drags you underground. | Needs **From the Caves**. Be asleep, and not on Peaceful. `/testfromthecavesbillysleep drag` skips to the drag, and `/testfromthecavesbillysleep status` inspects it. |
| `/testexposurecameraalex [player]` | Alex appears in front of your camera the next time you use it. | Needs **Exposure**. `/testexposurecameraalex now [player]` puts her there at once. |
| `/testexposurephotoalex [player]` | The next photo you take will have Alex in it. | Needs **Exposure**. `/testexposurephotoalex held [player]` does it to the photo in your hand. |
| `/theonewhostayed start <player> [copiedPlayer]` | A copy of a friend who left comes back and talks to you. | Multiplayer, and needs a text AI key. Use `/theonewhostayed selftest` when you are alone. `/theonewhostayed candidates <player>` shows who can be copied, `/theonewhostayed status` inspects it, and `/theonewhostayed stop` ends it. |

### Posing Alex for screenshots

| Command | What it does |
| --- | --- |
| `/takenalex stand\|cover\|reach\|cry` | Poses the nearest half-taken Alex, or puts a new one in front of you. |
| `/takenalex eyes half\|white\|green` | Changes her eyes. `/takenalex remove` takes her away. |
| `/takenalex eye take\|back` | Takes your own right eye until sunrise, or gives it back. |
| `/deformedalex gait idle\|walk\|run\|crawl\|stare\|reach\|retreat\|appear\|hunt_run\|hunt_crawl` | Changes how the nearest Deformed Alex moves. She must be within 48 blocks. |
| `/deformedalex play scream\|twitch\|lunge` | Plays one of her animations. |

### Natural-only and scripted events

- **Horse Freeze** stops a nearby horse.
- **Cave Ambiance**, **Sudden Breath**, and **Alex Breathing** are short sound events.
- **Unsent Message:** type something in chat, delete it or close the chat, and a sign may be waiting in front of you.
- **She keeps her threats:** if she threatens you on a sign, she may bring another horror mod's monster to you later.
- **Fake Discord Notification** has five world milestones: Minecraft days 3, 15, 35, 70, and 120. Each milestone can play a notification for one player, then place one authored sign behind them. Each one happens once per world.

### Testing The One Who Stayed

Start the event first with `/theonewhostayed start <player>` or `/theonewhostayed selftest`.

| Command | What it does |
| --- | --- |
| `/theonewhostayed testreply <player> <message>` | Shows what the copy of that player would answer. |
| `/theonewhostayed voice <player> <message>` | Acts as if that player had said the message out loud. |
| `/theonewhostayed clip <kind>` | Makes your copy play a voice clip: `meeting`, `suspicion`, `loaded` or `look`. |
| `/theonewhostayed eyes auto\|alex\|2x1\|tall\|2x2` | Shows the white eyes on the copy, in different shapes. |
| `/theonewhostayed vanish` | Makes the copy vanish now. |
| `/theonewhostayed data <player>` | Shows what is saved about that player. |

## Commands for every player

You don't need operator status for these.

| Command | What it does |
| --- | --- |
| `/spawnalex` | Spawns a basic Alex where you stand. |
| `/alex forget` | Alex forgets the nickname your friends gave you. Operators can use `/alex forget all` for everyone. |
| `/alexreport <note>` | Uploads your game log for bug reports, with IP addresses and your computer's user name removed, and gives you a link to send to the developer. Write what happened as the note. |
| `/alexpicture` | Shows every version of her photos on your own screen. `/alexpicture auto` goes back to normal. |

## Voice and memory features

### Voice echo

`/testvoiceecho [player]` replays a stored voice clip as an echo. It requires **Simple Voice Chat**, a ready voice-chat bridge, and at least one accepted captured clip. The debug command may use the target’s own clip in single-player/testing; ordinary gameplay tries to avoid immediately repeating the same speaker.

- `/testvoiceecho status` — capture, clip, rejection, loop-guard, and transcription diagnostics.
- `/testvoiceecho logs on|off|status` — voice debug logging.
- `/testvoiceecho analysis on|off|status` — optional analysis exports.
- `/alex voice trigger [player]` — same event under the `/alex` branch. `/alex voice status`, `/alex voice logs on|off|status` and `/alex voice analysis on|off|status` work the same way too.
- `/alex voice transcription on|off|status|runonce` — controls transcription processing.
- `/alex voice transcription key setplayer <player> <key>` / `/alex voice transcription key clearplayer <player>` — the same for one player.
- `/alex voice transcription live on|off|status` — controls live listening for The One Who Stayed, so the copy can answer what you say.
- `/alex voice transcription strict on|off|status` — when strict is on, playback requires an approved transcript.
- `/alex voice transcription key set <key>` / `/alex voice transcription key clear` — sets or clears the voice key until the server restarts. Treat keys as secrets; do not type or show them on stream.

### Chat, sign memory, and LLM controls

The easiest way to set your keys is the **AI Setup** screen in the game. These commands are for servers and testing.

The sign system uses in-game chat and approved voice transcripts. It only uses Minecraft gameplay, chat, voice chat, configuration, and mod state.

- `/alexllm status` — reports whether the sign LLM is ready and prints diagnostics.
- `/alexllm setkey <key>` / `/alexllm clear` — sets/clears the temporary runtime LLM key. Keep the key out of recordings and server logs.
- `/alexllm setplayerkey <player> <key>` / `/alexllm clearplayerkey <player>` — the same for one player.
- `/alexllm memorypeek [player]` — shows a saved disk-memory snippet. Do not show this on public recordings without checking it first.

## Cleanup and troubleshooting

| Situation | Command/action |
| --- | --- |
| Stop Moog City | `/alex moogcity stop [player]` |
| Stop Massive Null | `/testmassivenull stop [player]` |
| Stop Cave Crying | `/testcavecry stop [player]` |
| Cancel climb scene | `/testclimbbolt cancel [player]` |
| Cancel sky fall safely | `/skyteleport cancel [player]` |
| Bring someone back from the cat punishment | `/alexcatpunish release [player]` |
| Bring someone back from the Old World | `/testoldworld home [player]` |
| Lift her curse | `/alexmalediction clear [player]` |
| Give a taken eye back | `/takenalex eye back` |
| Stop automatic Director events | `/alex director silent on` or `/alex director autonomous off` |
| Restore automatic Director events | `/alex director silent off` and `/alex director autonomous on` |
| Diagnose a scene | Use that event’s `status` command, then `/alex director status [player]` |

### Practical failure fixes

| Message/behavior | Usually means | Fix |
| --- | --- | --- |
| `NO_VALID_SPAWN`, `INVALID_SPAWN`, or `NO_VISIBLE_SPAWN` | The event cannot place its entity safely or secretly. | Clear floor/headroom, load the area, and give the player room behind or beside them. |
| `not_in_cave` / `no_valid_anchor` | Cave Crying needs a real cave and concealed anchor. | Move underground into a natural-feeling cave/tunnel. |
| `NOT_SLEEPING` / `NO_BED_SPAWN` | The sleep event has no sleeping target or viable reveal position. | Sleep in a proper bed with free space around it. |
| `NO_VALID_DOOR` | Door Knocking cannot select a suitable door. | Use a closed, accessible door at a small base. |
| `NO_CLIP` / `VOICECHAT_NOT_READY` | Voice echo has no accepted capture or its integration is not ready. | Install/configure Simple Voice Chat, speak long enough to capture a clip, then retry. |
| `NOT_BOATING_ON_OCEAN` / `NOT_IN_A_BOAT` / `CHEST_BOAT` | The boat events need you in a normal boat. | Sit in a boat without a chest, on the ocean. |
| `NOT_UNDER_OPEN_SKY` | The event happens in the sky. | Go outside, with nothing above you. |
| `ANOTHER_ALEX_PRESENT` / `ALREADY_RUNNING` | There is only one Alex at a time. | Wait for the current scene to end, then retry. |
| “mod is not loaded” | An optional integration is absent. | Install the matching mod or use a core event instead. |

## Command ownership and scope

The command system is intentionally split by feature: `EventDirector` owns pacing; individual Controllers own their distinct cave, line-of-sight, spawn, and geometry checks; optional integrations remain optional. That is why similarly named commands can have different requirements.

Use commands to stage a moment. In normal survival play, leave room between major manifestations so players can notice the hint or pressure before the reveal.

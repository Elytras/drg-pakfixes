# DRG pak fixes

Pak mods for Deep Rock Galactic that fix bugs and performance problems in other mods and in the game
itself. Byte patches for the game's executable live in [drg-bitfixes](https://github.com/Elytras/drg-bitfixes).

Every pak is for the release build, now Season 7 (CL-169161, checked 2026-12-03: no fix ships a game file that
build changed). The three fixes that lived in `experimental/` during the Season 7 experimental moved to the top level.

Every pak is compiled from C++ by AssetGen, in a private repo; the Commit column names the commit of the
fix's source. All paks here were checked current against that repo's `main` at `9751dfad`.

## Install

Install with [MINT](https://github.com/trumank/mint). Add a pak by its local path or by its raw URL,
`https://github.com/Elytras/drg-pakfixes/raw/main/<Name>_P.pak`. Then place it as its row says:

- **Patch over:** the original mod stays installed. Put the fix **directly above** the original in the MINT
  list: the fix ships its own copy of some of the mod's files, and MINT keeps the copy of whichever mod is
  listed first. A patch is built against the version of the mod named in its row; after the mod updates,
  the patch can undo the update's changes to the files it carries.
- **Patch over, anywhere:** the original mod stays installed, and the fix can go anywhere in the list: it
  edits none of the mod's files and corrects it from outside.
- **Replacement:** remove the original mod and install the fix in its place.
- **Base game:** no other mod needed; anywhere in the list.

## Fixes

| Fix | What it fixes | Type | Original | Commit |
| --- | --- | --- | --- | --- |
| `AdvancedDarknessFix_P.pak` | Advanced Darkness scans every actor of the level for lights once a second, a 2-5 ms frame each second. The scan is spread over frames. | Patch over | [Advanced Darkness Reloaded](https://mod.io/g/drg/m/advanced-darkness-reloaded) (modfile 2845447) | `a4bc101e` |
| `AllCampaignsList_P.pak` | The mod's list of assignments is fixed at its build, so Season 7's new ones (the four Proficiency Unlocks, Xmas 2026 and its Old Hats and Tattoo) do not show. Builds the board's side list at each Space Rig load from every campaign the game ships, so later ones show too; Retirement and class campaigns are left to the game. Also restores the 50 campaigns the game dropped (events since Xmas 2020, Seasons 2 to 6, Relics of Hoxxes included), rebuilt from their old files rather than shipped as copies; finished ones stay finished. Works alone, or with the original, which then also adds its own custom hat assignment. Checked in game: 108 assignments alone, 109 with the original, none twice. | Replacement or patch over | [All Previous Campaigns Available](https://mod.io/g/drg/m/all-previous-campaigns-available) 1.8.0 (checked with; current is 1.15.1) | `0de6fdf8` |
| `AllyOutlinesFix_P.pak` | A teammate outlined only at the head; an empty resupply pod still outlined with "Disable Resupply Outline" on. | Patch over, anywhere | [Customizable Ally Outlines](https://mod.io/g/drg/m/customizable-ally-outlines) 1.7 | `9a60fa84` |
| `BuildInspectorFix_P.pak` | The page rebuilt every row on every hub open (6-12 ms); a row is now remade only when its builds change. Adds an "Always show names" box, for player names with four players or fewer. | Patch over | [Build Inspector](https://mod.io/g/drg/m/build-inspector) (modfile 4191394) | `5aa7bf70` |
| `CD2FastJson_P.pak` | Custom Difficulty 2 reads its JSON (difficulty files, settings) a character at a time in Blueprint: 69 ms for a 56 KB difficulty, 128 ms for 123 KB. Its JSON reader is replaced with one that hands the bulk to natives, 4 to 8x faster on large files (18 ms and 16 ms). It accepts and refuses the same texts and builds the same values as CD2's own, quirks included; checked on 181 texts offline and 10 in game. | Patch over | Custom Difficulty 2, update 18f1: not on mod.io | `8533ddcf` |
| `CD2FrozenFix_P.pak` | An enemy's "Materials" override is lost when the enemy is frozen and thawed. | Patch over | Custom Difficulty 2, updates 17, 18 and 18f1: not on mod.io | `7c2d9ef7` |
| `CD2VeteranFix_P.pak` | Enemies that CustomVeterans puts in another's place are not announced as spawned, so CD2's controls for their descriptor and other mods miss them. | Patch over | Custom Difficulty 2, update 18f1: not on mod.io | `9a05fb20` |
| `ColorfulSugarFix_P.pak` | Red sugar draws plain grey from the second mission on. Checked on experimental: the sugar material keeps its parent in a second mission in a row. | Patch over | [Colorful Sugar](https://mod.io/g/drg/m/colorful-sugar) 1.0.2 | `c5997301` |
| `CombinedPresetsFix_P.pak` | Vanity presets saved on Season 7 lost the sideburns and the armor paintjob (the new tattoo slots moved them past the mod's fixed list), and copying a look to another dwarf converted the eyebrows instead of the paintjob: presets now save every wardrobe slot, and copying converts the armor and paintjob by name. Also looks for the pickaxe menu among the open windows instead of walking every widget twice a second (4 ms/s on the Space Rig). | Patch over | [Combined Presets](https://mod.io/g/drg/m/combined-presets) 4.14 | `103cb7fe` |
| `CritterListFix_P.pak` | A host crash (access violation reading 0x130) in the critter cull, and new critters stopped for the rest of a mission. The same crash as drg-bitfixes' `critter_cull_crash_fix.lua`: install one or the other. Host only. | Base game | Base game | `c90d952f` |
| `CustomVanityFix_P.pak` | Each custom item was fetched 18 times per level load; now once. | Patch over | [Custom Vanity Framework](https://mod.io/g/drg/m/custom-vanity-framework) 1.1.2 | `988b0d3b` |
| `DownStatFix_P.pak` | 6-9 ms on every hub open and every 2D/3D switch: each of the mod's four pages now fills as it is shown. | Patch over | [downed stats/downed record](https://mod.io/g/drg/m/downed-statsdowned-record) 1.4.0 | `a9a4bdb9` |
| `DRGLibFastJson_P.pak` | DRGLib's JSON reader, used by the mods built on DRGLib, reads a character at a time in Blueprint: 77 ms for a 56 KB file, 127 ms for 123 KB. Replaced with the same fast reader as CD2FastJson, 4 to 10x faster on large files (18 ms and 13 ms), with DRGLib's own results; checked on 181 texts offline and 10 in game. Stacks with other DRGLib patches: it carries only DRGLib's JSON library. | Patch over | [DRGLib](https://mod.io/g/drg/m/drglib) 4.8.1 | `8533ddcf` |
| `EnemyRadarFix_P.pak` | A hub close could delete the settings file, so the radar lost its settings. The radar also re-added every dot to its canvas on every update. | Patch over | [Enemy Radar](https://mod.io/g/drg/m/enemy-radar) 2.2.1 | `fd1f143c` |
| `HealthNumberFix_P.pak` | Searched every widget once a second for the mission HUD, all session (1.5 ms/s); reads it off the HUD actor. It no longer waits for the HUD all mission when the HUD is set up twice. | Patch over | [Health Number](https://mod.io/g/drg/m/health-number) 1.6 | `bfb1b556` |
| `InsectSwarmFix_P.pak` | A honeycomb destroyed instead of killed left its swarm flying; the swarm now goes with the comb. Host only. | Base game | Base game | `faec5e23` |
| `MEVFix_P.pak` | MEV built for Custom Difficulty 2 without its hook on a game file: the pak carries its own asset registry, so CD2 finds MEV's 99 enemy descriptors on its own (checked on experimental: CD2 takes every one as a base enemy). The four Nuke spitball infectors get their tinted weak spots back, lost since Season 6. Every other MEV file is as MEV cooked it. | Replacement | More Enemy Variants 5.4: not on mod.io | `47d64279` |
| `MissionTimerFix_P.pak` | The timer formatted in Blueprint every frame (4.6 ms/s); formatted natively and set only when it changes. | Patch over | [SimpleMissionTimer](https://mod.io/g/drg/m/simplemissiontimer) 0.4.3 | `112536cd` |
| `MOTDFix_P.pak` | Message presets past slot 0 were not kept; the Stat Track page builds its history texts once a level, not on every show; with Kill Tracking off, a level end writes only the settings, not the whole stats history (14.8 MB for one player). | Patch over | [MOTD + Stat Track](https://mod.io/g/drg/m/motd-stattrack) 2.4.0 | `2ebec5f6` |
| `MPBLevelCapFix_P.pak` | The Greenbeard Helper's "Under Level" box stopped at 300; it now goes to 10000. | Patch over | [More Players Balanced](https://mod.io/g/drg/m/more-players-balanced) 4.1.2 | `3655a288` |
| `OptionsAudioFix_P.pak` | The hitch on the escape menu's Options button: the audio-output row listed the system's audio devices 2 + 4n times for n devices; now once. | Base game | Base game | `efed4287` |
| `PlayerTitleFix_P.pak` | Searched every widget for the Space Rig HUD once a second (1.9 ms/s); keeps the HUD it found. | Patch over | [Custom Player Title](https://mod.io/g/drg/m/custom-player-title) 1.0 | `988b0d3b` |
| `SeasonChallengesFix_P.pak` | The game crashes at launch: the mod ships the pre-Season 7 season settings, which lack Season 7. Rebuilt on Season 7's settings with the mod's one change, 5 active challenges. | Replacement | [Season Challenges Expanded](https://mod.io/g/drg/m/season-challenges-expanded) 1.2 | `75703545` |
| `SpectatorCamFix_P.pak` | Every player's spectator camera traced each frame with nobody spectating (6.7 ms/s); a camera ticks only while viewed. | Patch over | [Better Spectator](https://mod.io/g/drg/m/better-spectator-reloaded) (modfile 2845449) | `988b0d3b` |
| `StatTrackerFix_P.pak` | On a client the tracker could stay on a HUD the server had replaced, out of sight; it is put back on the current one. Not yet checked in game. | Patch over | [Live Mission Stat Tracker +](https://mod.io/g/drg/m/live-mission-stat-tracker-plus) 1.7.0 | `15e17406` |
| `TemperatureNumberFix_P.pak` | Searched every widget once a second for the mission HUD, all session on the Space Rig (2 ms/s); reads it off the HUD actor. It no longer waits for the HUD all mission when the HUD is set up twice. | Patch over | [Temperature Number](https://mod.io/g/drg/m/temperature-number) 1.1.6 | `bfb1b556` |
| `TerrainSyncFix_P.pak` | Two multiplayer terrain desyncs: a client sees an alien egg without its egg-sack terrain, or keeps the Caretaker vault's placeholder terrain (it blocks shots, and standing on it drops you through the map). Host only. Install through MINT, never loose in `Paks`. **No longer needed:** Season 7 (CL-169161) fixes both in the game, so remove it; the pak stays here only so old links keep working. | Base game | Base game | `43e1016a` |
| `VanityEraserFix_P.pak` | The game crashes at load: the mod ships the pre-Season 7 vanity settings (`GD_Vanity`), which Season 7 changed (the tattoo preview and two category icons are gone). Season 7's settings with the mod's one change, no DLC-locked items. **Keep the original on**: the unlocks are the original's, so this alone does nothing. **Put it above the original** (or give it a higher priority number): below it, the game still crashes. Checked on the Season 7 experimental (CL-165596, CL-166125): with the original and the fix above it, the game reaches the Space Rig and the class and armor locks read empty; with the fix below it, the game crashes at load; the fix alone leaves every lock in place. The vanity screens are not yet looked at. Rebuilt on CL-168013's settings, which reorder the category icons; not yet loaded on that build. | Patch over | [Vanity Restriction Eraser](https://mod.io/g/drg/m/vanity-restriction-eraser) 5.1.1 (5.0 too) | `d00aed0c` |
| `WeaponRangesFix_P.pak` | The bug check, ten times a second, walked every pawn of the level and restyled every flying one. It now lists the pawns once a second and works on the flying enemies it has cached. | Patch over | [Visible Weapon Ranges](https://mod.io/g/drg/m/visible-weapon-ranges) 2.0.1 | `89826240` |

Notes:

- **Host only** fixes do their work on the host; clients may install them, and they then do nothing.
- `CD2FrozenFix_P.pak`: Custom Difficulty 2 paints materials on each machine, so every player who runs CD2 wants it.

## Original authors

A **Patch over** or **Replacement** fix carries edited copies of the original mod's Blueprints. They are here because the fixes would otherwise go unshipped, not to replace anyone's work: if you are the
author of a mod listed above and want its fix or build taken down, open an issue and it will be removed.

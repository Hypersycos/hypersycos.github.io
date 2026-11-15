---
layout: project
title: Slay the Spire 2 Mods
date: 2026-04-21
named_links: [{name: "More Saves", type: "GitHub", url: https://github.com/Hypersycos/MoreSavesSTS2},
              {name: "More Saves", type: "Nexus Mods", url: https://www.nexusmods.com/slaythespire2/mods/225},
              {name: "Fix Modded Profile Sync", type: "GitHub", url: https://github.com/Hypersycos/FixModdedProfileSync},
              {name: "Fix Modded Profile Sync", type: "Nexus Mods", url: https://www.nexusmods.com/slaythespire2/mods/406}]
links: {"GitHub": "https://github.com/Hypersycos?tab=repositories&q=slay-the-spire-2",
        "Nexus Mods": "https://www.nexusmods.com/profile/Hypersycos/mods?gameId=8916"}
technologies: [Godot, Harmony, BepinEx]
languages: [C#]
skills: [Reverse Engineering]
description: "Two [Slay the Spire 2](https://store.steampowered.com/app/2868840/Slay_the_Spire_2/) mods: [one](https://www.nexusmods.com/slaythespire2/mods/406) fixed a race condition with steam cloud syncing, and [the other](https://www.nexusmods.com/slaythespire2/mods/225) enables users to have multiple simultaneous run save files."
images: [{name: "Modified_Menu", description: "The modded main menu, displaying Singleplayer as an option even though there is a current run saved (indicated by the \"Abandon Run\" button)"},
         {name: "Multiplayer_Menu", description: "The modded multiplayer main menu, similarly showing Host as an option with a current multiplayer run saved"},
         {name: "Singleplayer_Continue", description: "The modded singleplayer continue menu"},
         {name: "Singleplayer_Abandon", description: "The modded singleplayer abandon menu"},
         {name: "Multiplayer_Continue", description: "The modded multiplayer continue menu"}]
project_tags: {group: 1, motivation: "Self-Started"}
---

## Overview

### [More Saves](https://www.nexusmods.com/slaythespire2/mods/225)

I found it frustrating that Slay the Spire 2 did not allow for multiple concurrent multiplayer save files, as it's extremely inconvenient when trying to play with different friend groups, so I implemented this mod to solve that issue!

### [Fix Modded Profile Sync](https://www.nexusmods.com/slaythespire2/mods/406)

Upon receiving feedback from a player that their saves were not transferring between devices, despite verifying that [More Saves](#More Saves) was interacting correctly with the steam cloud, I discovered that there was a race condition between Slay the Spire 2 loading mods and syncing its cloud saves. This mod fixed that issue, and I also reported it to the developers who fixed it in the next patch.

## Technical Details

### [More Saves](https://www.nexusmods.com/slaythespire2/mods/225)

#### Code Structure
All patches are located in `/Patches/SavePathPatch.cs`. The backend functionality is in `RunSaveManagerPatch` and `SaveManagerPatch`, while the other patches hook into the UI. `/Screens/` contains the code which produces the new UI elements.

#### Save Path Modification

Slay the Spire 2's run saving functionality uses semi-hard-coded paths - they use static string properties, which by default refer to `/<profile>/saves/current_run.save/` and `/<profile>/saves/current_run_mp.save/`. To allow for multiple simultaneous saves I hook into these string properties and redirect them to `/<profile>/saves/MoreSaves/<run>.spsave` (or `.mpsave` for multiplayer runs), where `<run>` is determined by properties of the run.

These properties are serialized when a run is created, continued or abandoned, and then the default in-game functionality is used - allowing STS2's internal serialization to entirely change without breaking the mod (as long as it still uses the static string properties, which seems likely to persist unless the devs implement their own multi-save functionality).

STS2's progression capabilities are already resilient to issues created by different runs completing at different times, since this functionality is already required by the ability to have separate singleplayer and multiplayer runs.

#### UI

To keep the UI consistent with the base game I use the multiplayer join menu as a base for my new sub-screens. `NewBaseScreen.cs` handles stripping the base interactions and also provides common functionality, while the other files in `/Screens/` implement the sub-screen specific behaviour. 

### [Fix Modded Profile Sync](https://www.nexusmods.com/slaythespire2/mods/406)

The game uploaded modded profiles to the steam cloud as expected. Steam cloud data was downloaded once, upon the game launch. However, the startup logic began syncing the local and cloud files before the function call which set the IsRunningModded flag. Because of this, modded profiles were very unlikely to have their data properly downloaded and synced, as the IsRunningModded flag is used to determine profile paths (specifically, whether 'modded/' should be appended).

The mod used a patch on `LaunchMainMenu`, checking whether the `IsRunningModded` flag was set. If not, the patch did nothing, but if it was it forced the cloud to be synced again.
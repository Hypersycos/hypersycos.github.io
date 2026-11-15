---
layout: project
title: Arkshot Mods
date: 2023-03-10
named_links: [{name: "MultiplayerSync", type: "GitHub", url: https://github.com/Hypersycos/Arkshot-MultiplayerSync},
              {name: "MorePlayers", type: "GitHub", url: https://github.com/Hypersycos/Arkshot-MorePlayers},
              {name: "StaminaPlus", type: "GitHub", url: https://github.com/Hypersycos/Arkshot-StaminaPlus},]
links: {GitHub: "https://github.com/Hypersycos?tab=repositories&q=Arkshot"}
technologies: [Unity, Harmony, BepinEx]
languages: [C#, .NET CIL]
skills: [Reverse Engineering]
description: "Three mods for [Arkshot](https://store.steampowered.com/app/468800/Arkshot/): [a framework](https://github.com/Hypersycos/Arkshot-MultiplayerSync) for networking mod configurations across lobbies, [a mod](https://github.com/Hypersycos/Arkshot-StaminaPlus) to change all stamina costs and boons, as well as [one which](https://github.com/Hypersycos/Arkshot-MorePlayers) uncaps the max player count."
images: [{path: "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/468800/header.jpg", preview: true}]
project_tags: {group: 1, motivation: "Self-Started"}
---

## Overview

This page describes three mods for the Unity game [Arkshot](https://store.steampowered.com/app/468800/Arkshot/), implemented using BepinEx and HarmonyX:
- [Arkshot-MultiplayerSync](https://github.com/Hypersycos/Arkshot-MultiplayerSync), a framework for networking mod configurations
- [Arkshot-MorePlayers](https://github.com/Hypersycos/Arkshot-MorePlayers), which increases the maximum player count of a lobby beyond 4
- [Arkshot-StaminaPlus](https://github.com/Hypersycos/Arkshot-StaminaPlus), a mod which allows customisation of the stamina costs (and generation) of different actions and powerups

Installation instructions can be found in the README of each mod.<br>
**Note:** Arkshot is multiplayer only and there is no active playerbase, so you would need a friend.

### Context

[Arkshot](https://store.steampowered.com/app/468800/Arkshot/) is a bow-based FPS game which is a hybrid between a party game and a competitive arena shooter. When playing it with my friends we treat it casually, and found some of the stamina limitations to have negative effects on our enjoyment. There's also more than 4 of us, but the game limits lobbies to 4 players. I created these mods to solve these problems for us.

## Technical Details

### MultiplayerSync

MultiplayerSync provides an API which allows mods to register themselves as requirements for joining a lobby, as well as sync arbitrary values and BepinEx ConfigEntry instances. Mod registration can be conditional, such that if a client's config would be identical to vanilla even with the mod loaded other clients will not be required to have the mod loaded.

If a client does not have a required mod installed when joining a lobby, they immediately leave and a pop-up appears listing their missing mods. If the host does not have a mod and the client does, the default config is used. Upon a successful join the OnJoin event is called, allowing mods to handle the change in configuration.

Required mods and synced data are stored in static Dictionaries. When a lobby is created these are added to the Photon room custom properties, and when a modded client joins it reads the synced data from this. Custom serialization functions were required for this. The read function is called by a Prefix patch, and the function which writes these properties is called by a function call injected by a CIL transpiler.

### MorePlayers

MorePlayers registers itself as a conditional [MultiplayerSync](#multiplayersync) requirement if the maxPlayerCount is greater than 4.

It uses a transpiler on the `createRoom` method to replace the hard-coded constant on the room size with a read of the config variable.

It also patches the `spawnPlayer` method. The vanilla game delays your respawn by `player_id / 4f`, presumably to help avoid spawning players in the same location. However, when this delay becomes greater than 1, players enter an infinite respawn loop upon dying. To avoid this, the delay is replaced with `id % 4 / 4f`. During the initial spawn, as well as if no free spawn-point can be found on respawn, the player's id is used as an index in the spawn point list - however this causes issues if there are more players than spawn points. This fallback is replaced with `id % spawn_count`.

### StaminaPlus

StaminaPlus utilises MultiplayerSync's `SyncedConfigEntry` to sync the modified stamina costs between clients.

The default stamina costs are hard-coded into the game dll, so a transpiler was required to modify these. The hard-coded values are replaced with reads of the `SyncedConfigEntry` values, produced by `SyncedEntry.GetValueIL`. Some modifications also required more complicated changes in logic, such as inserting or bypassing branches. To simplify this I created a set of helper functions which perform certain tasks, such as finding a specific CIL instruction. These can be found under the `Helpers` class. A few simple examples of their use are found below, while more complex branches and logic that requires injecting local variables can be found in `Plugin.cs`.

{% capture maxstam-code %}
```csharp
foreach (CodeInstruction instr in SkipCond(instr => NextF(instr, 100f)))
{
    yield return instr;
}
foreach (CodeInstruction instr in maxStamina.SyncedEntry.GetValueIL())
{
    yield return instr;
}
```
{% endcapture %}
{% include figure.html ref="replace-maxstamina" content=maxstam-code float=false label="Code Snippet" desc="Replaces the next instance of the hard-coded literal `100f` with a read of `maxStamina`, leaving the instructions up to the read intact." %}

{% capture dash-code %}
```csharp
//only check stamina >= 0 if dash has a stamina cost
Label skipStaminaCheck = generator.DefineLabel();
foreach (CodeInstruction instr in dashCost.SyncedEntry.GetValueIL())
{
    yield return instr;
}
yield return new CodeInstruction(OpCodes.Ldc_R4, 0f);
yield return new CodeInstruction(OpCodes.Ble, skipStaminaCheck);
foreach (CodeInstruction instr in PassX(4))
{
    yield return instr;
}

CodeInstruction last = GetNext();
last.labels.Add(skipStaminaCheck);
yield return last;
```
{% endcapture %}
{%- capture dash-desc -%}
Modifies the existing branch, which checks {% include custom-highlight.html language="csharp" code="stamina ^o:>^/ ^m:0^/" %}, with a branch that checks {% include custom-highlight.html language="csharp" code="dashCost ^o:<=^/ ^m:0^/ ^o:||^/ stamina ^o:>^/ ^m:0^/" %}
{%- endcapture -%}
{% include figure.html ref="replace-dash" content=dash-code float=false label="Code Snippet" desc=dash-desc %}

This approach is fragile to changes in the code-base, but the game has not been updated since 2020 so this is not too big a concern.

## Reflections

### What I Learned

- .NET decompilation and the CIL language
- How Harmony patches work, and when different types (Postfix/Prefix and Transpilers) are appropriate
- The basics of Photon networking

### What I'd Do Differently

The mods were ultimately primarily designed for me and my friends to use, and the game has basically no players, so I didn't include some more player-friendly features. If this was not the case, I would implement

- An in-game config editor for StaminaPlus
- More robust property management
    - currently the text string for `SyncedEntry` can be specified entirely by the mod, easily allowing for conflicts
- Better handling of clients not having mods
    - Entirely unmodded clients are able to join modded servers, and wouldn't know any better
    - Some mods (such as StaminaPlus) would easily be capable of gracefully falling back to an unmodded state if some clients didn't have them
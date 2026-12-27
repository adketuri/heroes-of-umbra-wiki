---
title: Loadouts
description: Configure loadouts to easily swap gear/skill sets.
published: true
date: '2026-12-15T00:47:53.136Z'
tags: []
editor: markdown
dateCreated: '2026-12-15T00:35:26.367Z'
---

It's possible to configure loadouts to easily swap between equipment or character builds. This is all for the moment driven through the chat interface using the `/kit` command.

# How it works
Kits are shared across all characters and given a unique name. Once created, a kit stores:
* Stat points
* Skill Points
* Equipment (Orbs + Gear)
* Hotkeys
* Active Pet

## Create a kit
Use the `/kit save <name>` command. For example, if you want to save a kit named fireball: 

`/kit save fireball`

This saves the current stats/skills/equipment to a kit, to easily swap to it later. If you change the loadout for any reason (new gear), you can update that kit with the same command.

## Switch kits
Swap to another kit you've saved with the `/kit use <name>` command. It will do what it can, even if something is not present. For example, the game will let you know if there are any issues with missing gear or stat points.

## Hotkeys
Kits can also be bound to a hotkey, holding a modifier key (ctrl, shift, etc) as well as a number button.

Open your settings.ini file and specify a modifier:

`kitModifier=/`

The hotkey is specified in-game with a chat command:

`/kit hotkey fireball 1`

Now when you **hold the / key** and **press 1**, it'll switch to that loadout.

## Other things
`/kit unbind <key>` to unbind a hotkey.
`/kit delete <name>` to delete a kit.
`/kit list` will list all kits.

If the kit would require changing stats or skills, it'll attempt to use a reset potion.


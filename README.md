# Leather Engine

> [!WARNING]
> This fork is DEPRECATED and will no longer be maintained.
> Please DO NOT make your mod with this!!!!
> I recommend using either [Troll Engine](https://github.com/riconuts/fnf-troll-engine) or [FunkinGodot](https://github.com/cherrythecool/FunkinGodot/)

![Repo Size](https://img.shields.io/github/repo-size/Vortex2Oblivion/LeatherEngine) ![Open Issues](https://badgen.net/github/open-issues/Vortex2Oblivion/LeatherEngine) ![License](https://badgen.net/badge/license/GPL-3.0/green)
[![CI build](https://github.com/Vortex2Oblivion/LeatherEngine/actions/workflows/workflow.yml/badge.svg)](https://github.com/Vortex2Oblivion/LeatherEngine/actions/workflows/workflow.yml)
[![github-pages](https://github.com/Vortex2Oblivion/LeatherEngine/actions/workflows/pages.yml/badge.svg)](https://github.com/Vortex2Oblivion/LeatherEngine/actions/workflows/pages.yml)
[![Discord](https://img.shields.io/discord/1142524994258215053.svg?logo=discord)](https://discord.gg/fnuhPNqzdZ)

![Logo](https://github.com/Leather128/LeatherEngine/blob/58ec86c56829fb47b32d6313b16b50c8aa242f24/art/Logo.png)

This is the repository for Leather Engine, an engine created for making and playing mods for Friday Night Funkin'.

## Links

- [Discord Server](https://discord.gg/fnuhPNqzdZ)

- [Gamebanana Page](https://gamebanana.com/mods/334945)

- [Some Mod Ports](https://github.com/Leather128/LeathersFNFModPorts)

## For macOS users
If the game doesn't launch, try running
```sh
sudo xattr -d com.apple.quarantine LeatherEngine.app
```

## Build Instructions

### IMPORTANT

For build instructions go to [BUILD.md](https://github.com/Vortex2Oblivion/LeatherEngine/blob/main/build/BUILD.md)

## Features

> 1-21+ Key Support

What does this mean? Well, now if you want, you can choose a different amount of arrows / keys! (Aka different from 4), this feature goes up to 21 by default, but can be increased with mods (no source code required).

> Full mod support with Polymod (with a mod loader)!

Support for custom songs, characters, stages, weeks, cutscenes (dialogue, and video), all without modifying the source code! All you have to do is follow a guide that I will be making in the future and then you can make as many mods as you want!

> Custom Cutscenes

Dialogue and video cutscenes can now be used without coding them in! (Although, in the future you will have the option to manually code them)

> Custom Note Types

You can have different note types that give different amounts of health or give damage on hit. They can be more advanced if you want however, since modcharts can access what note type the last note hit was.

> More to come...

## Credits

- KadeDev - Code for downscroll & Modcharts

- SrPerez - Original 9 Key and 6 Key Designs

- larsiusprime - Scrollable Drop Down Menu

- Video LAN Team - People who made VLC Media Player (the thing the game uses to play videos)

- Ronezkj15 - Some Ideas + New Leather Engine Logo

- ShadowMario - Color Swap Shader (for notes and stuffs) + some really weird modchart stuff that im too stupid to know lol

- larsiusprime + Polymod Contributors - [polymod](https://github.com/larsiusprime/polymod) (funny cool mod loader!!!)

- TheZoroForce240 + FNF-Modcharting-Tools Contributors - [note modifying events (mania changes but modified to work with change ui skin too) generated with song code. Instead of right on the spot](https://github.com/TheZoroForce240/LeatherEngine/blob/main/source/states/PlayState.hx#L1432) and [fnf-modcharting-tools](https://github.com/TheZoroForce240/FNF-Modcharting-Tools) (cool modchart shits, check them out!!!)

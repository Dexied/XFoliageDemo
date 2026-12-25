# XFoliage

### Interactive Foliage | Multiplayer & MassEntity Respawn

![XFoliage - Generate, Interact, Respawn](docs/XFoliage.jpg)

**XFoliage** is an Unreal Engine code plugin by **DEXIED** that turns hierarchical instanced static meshes into interactive, network-aware foliage. Give individual trees, shrubs, rocks or other resource meshes their own gameplay state, generate them in the editor or at runtime, and regenerate resources using a MassEntity-based respawn system.

[Fab](https://www.fab.com/listings/2f78457b-a67a-4b1b-a43c-28c7c6cc9bac) · [Video](https://youtu.be/EZnYwN_ucas) · [Documentation](https://github.com/Dexied/XFoliageDemo/wiki) · [Discord Support](https://discord.gg/mqV52Qf) · [More DEXIED plugins](https://www.fab.com/sellers/Dexied)

> [!IMPORTANT]
> This public repository contains the **demo project**, not the commercial XFoliage plugin. Obtain the plugin on Fab before opening the demo. This repository does not grant access to or redistribute the plugin itself.

## Features

| Feature | What it does |
| --- | --- |
| **HISM rendering** | Renders many foliage instances through a Hierarchical Instanced Static Mesh component while keeping per-instance gameplay objects. |
| **Editor & runtime generation** | Generates instances within a configurable radius and traces against selected surfaces. Supports random rotation, scale ranges and surface-normal alignment. |
| **Interactive instances** | Query an instance by index; show, hide and extend its behavior through Blueprint events or C++. |
| **Resource gathering** | A mining actor and mining instance object provide per-instance health and damage for custom harvesting systems. |
| **MassEntity respawn** | Processes respawn timers in parallel MassEntity chunks, checking for nearby blocking actors before restoring an instance. |
| **Multiplayer** | Uses Unreal replication for instance transforms, visibility and mining health. Implement authoritative harvest interactions on the server. |
| **Effects** | Configure separate Niagara/legacy particle effects and sounds when instances appear or disappear. |
| **Culling & customization** | Adjust start/end cull distances, choose the instance UObject class and override Blueprint-native functions. |

## Requirements

- **Unreal Engine 5.9** for this demo project.
- A compatible version of XFoliage, installed from Fab.
- The plugin descriptor declares dependencies on the engine plugins Niagara, MassAI and MassGameplay. The demo also enables Bridge. Allow Unreal to enable required dependencies if prompted.
- A supported native C++ toolchain may be needed because this is a C++ demo project. If Unreal prompts for compatible project modules, build them with the toolchain for your installed engine.
- Check the current Fab package for officially supported engine versions and target platforms. A platform listed in a descriptor does not imply that the demo has been compiled or tested on that platform.

## Open the demo

1. Download or clone [XFoliageDemo](https://github.com/Dexied/XFoliageDemo).
2. Install XFoliage for Unreal Engine 5.9 from your Fab library in the Epic Games Launcher, or make the licensed compatible plugin available in your project's `Plugins` folder.
3. Open `XFoliageDemo.uproject` with Unreal Engine 5.9. If Windows asks for an engine association, right-click the project file, choose **Switch Unreal Engine version...**, and select your installed compatible engine.
4. Enable any required plugins if prompted, rebuild project modules if needed, and reopen the project.
5. Open `/Game/XFoliageDemo/Maps/L_XFoliageDemo` in the Content Browser if it does not open automatically. Press **Play** to explore the demo.

The demo includes example foliage and mining actors, player logic, effects and a sample level. Use those assets as references for your own game's interaction flow.

## Use XFoliage in your own project

1. Enable XFoliage and its dependencies in your project.
2. Place an **XFoliageActor** or create a Blueprint derived from it. Assign a static mesh through **Instance Static Mesh**.
3. Set the generation parameters, including **Max Instance Count**, **Max Spawn Radius**, **Min Scale**, **Max Scale**, surface alignment and rotation options.
4. Configure the object types and surface filters for the geometry you want to place foliage on.
5. Click **Generate Foliage** in the actor Details panel, or call the Blueprint node at runtime.
6. For health-based harvesting, derive from **XFoliageMiningActor**, set **Max Instance Health**, and implement damage/harvest input in your own gameplay code.
7. For respawn, choose **Respawn Time**, **Block Respawn Radius**, and **Block Respawn Actor Classes**. Explicitly schedule hidden instances for respawn after harvesting.

For the actor types, configuration field guide, interaction flow and troubleshooting, see the [Quick Start](docs/QuickStart.md).

## Multiplayer workflow

Keep resource interactions authoritative on the server. Use the actor and HISM instance index to identify the resource, apply damage or hide/show it through your own server-authorized interaction flow, and rely on the plugin's replicated state for clients. Do not have clients independently regenerate the same shared resource group.

## Documentation & support

- [XFoliage Wiki](https://github.com/Dexied/XFoliageDemo/wiki) — additional setup and reference material; use the current Quick Start for the UE 5.9 demo.
- [Discord server](https://discord.gg/mqV52Qf) — questions, support and feedback.
- [DEXIED on Fab](https://www.fab.com/sellers/Dexied) — other Unreal Engine plugins.

Copyright © 2027 DEXIED / Sultan Sultanov. XFoliage is distributed separately through Fab under its applicable license.
# Abyss Editor

## What is Abyss Editor? ##
Abyss Editor is a Terrain (Optoctreepatch) Editor for Subnautica & Subnautica Below Zero. Built on top of [Reef Editor](https://github.com/eternaight/sn-terrain-edit) and Void Editor, there are tons of features, fixes, and performance improvements for you to enjoy!

**Current OS Support:**

| Operating System      | Support         | 
|-----------------------|-----------------|
| Windows               | ✅              |
| Linux                 | ✅              |
| MacOS                 | ✅              |

Downloads are available on nexus [here](https://www.nexusmods.com/subnautica/mods/3298)

<hr>

> [!NOTE]
> Major improvements and features over [Reef Editor](https://github.com/eternaight/sn-terrain-edit):
> - Significant performance increases
> - Batch loading/removing without wiping progress
> - Improved tools (smoothing, adding, etc.)
> - Discord RPC & scene light customization
> - Fixed exporting (no more corrupted or cubed batches)
> - Terrain works anywhere in the Subnautica world, including the void/negative batches
> - Faster saving, loading, and exporting
> - Auto-loading materials, brush toggling, batch grids, and more

<hr> 

> [!TIP]
> **How to use Abyss Editor:**
> 1. Click Play to enter the editor. 
> 2. Head to the gear icon to set your Subnautica installation path and adjust any settings. 
> 3. From there, load batches via an optoctreepatch file or batch numbers (findable in-game via F3 — they define a diagonal box of terrain). 
> 4. Once loaded, modify the terrain freely. Use tooltips or the help menu if you're unsure about a tool.
>
> **Loading your edits:**
> 1. Install [Terrain Patcher](https://github.com/Esper89/Subnautica-TerrainPatcher) and unzip into your Subnautica\BepInEx\plugins folder.
> 2. You can leave patches anywhere inside your plugins folder, check in-game to see your edits.

<hr>

> [!IMPORTANT] 
> **Development Setup:**
> 1. Download the repo and open it in Unity (6000.3.9f1). It may take some time to import the project fully.
> 2. Open the MainMenu scene or the AbyssEditor scene within Assets/AbyssEditor/Scenes
> 3. You can now use Abyss Editor through the Unity Editor or build an executable, its that easy!
>    
> **Contributing:**
> Right now, we are open to pull requests. But I would recomend contacting me on discord (@jbeast291) or creating a draft pull request first with what you plan to change.

# Contributors
Active Developers: Jbeast291 (Lead Dev), Kallie23 (Assistant Dev)

Past Developers: Metious, Lyonic, Eterna (original creator of [Reef Editor](https://github.com/eternaight/sn-terrain-edit))

### Credits:
  - Main Menu Images: OliveGarden

## License

Copyright © 2026 Jbeast291 & Kallie23

This program is free software: you can redistribute it and/or modify it under the terms of version
3 of the GNU Affero General Public License as published by the Free Software Foundation.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without
even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Affero
General Public License for more details.

You should have received a copy of the GNU Affero General Public License along with this program.
If not, see <https://www.gnu.org/licenses>.

Additional permission under GNU AGPL version 3 section 7

If you modify this Program, or any covered work, by linking or combining it with Subnautica (or a
modified version of that program), containing parts covered by the terms of its license, the
licensors of this Program grant you additional permission to convey the resulting work.

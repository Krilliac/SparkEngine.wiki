# Game Modules

SparkEngine ships with **ten** fully playable game modules that double as genre showcases and integration tests. Each module is a shared library (DLL on Windows, `.so` on Linux) that implements the `Spark::IModule` interface and wires specific engine subsystems together to demonstrate one genre's conventions.

> **Building your own:** see [Creating a Game Module](Creating-a-Game-Module) for the step-by-step integration tutorial. This page catalogs what already exists.

---

## The catalog

| Module | LOC | Genre / focus | Key engine subsystems wired |
|--------|-----|---------------|------------------------------|
| [SparkGame](#sparkgame)                     | ~870   | Base / showcase — a bit of everything | All core subsystems |
| [SparkGameFPS](#sparkgamefps)               | ~22.7K | First-person shooter | Weapons, player controller, multiplayer, AI |
| [SparkGameMMO](#sparkgamemmo)               | ~10.0K | Massively multiplayer online | AreaServer, WorldServer, persistence, dialogue |
| [SparkGameRPG](#sparkgamerpg)               | ~5.1K  | RPG mechanics | Save, animation, AI, cinematic, quest, dialogue |
| [SparkGameARPG](#sparkgamearpg)             | ~3.3K  | Diablo-style action RPG | Combat, loot, abilities, dungeon generation |
| [SparkGameOpenWorld](#sparkgameopenworld)   | ~4.9K  | Large-world exploration | Seamless streaming, origin rebasing, weather |
| [SparkGamePlatformer](#sparkgameplatformer) | ~4.1K  | 3D platformer | Player controller, destruction, audio, save |
| [SparkGameRTS](#sparkgamerts)               | ~3.3K  | Real-time strategy | AI director, events, audio, destruction |
| [SparkGameRacing](#sparkgameracing)         | ~3.8K  | Vehicle racing | Vehicle physics, camera, audio, cinematic |
| [SparkGameVisualScript](#sparkgamevisualscript) | ~370 | Script-only module | Visual scripting graphs, zero C++ game logic |

All ten are auto-discovered at CMake configure time via `GameModules/*/CMakeLists.txt` and toggled by `BUILD_GAME_MODULES` (ON by default).

---

## SparkGame

**Purpose:** baseline module with a `GameplayShowcase` scene that walks new contributors through every subsystem at least once. Always built first; other modules inherit from its CMake targets.

- **Source:** `GameModules/SparkGame/Source/`
- **Primary headers:** `Core/SparkGame.h`, `Core/GameplayShowcase.h`

## SparkGameFPS

**Purpose:** production-scale first-person shooter showcase — the largest game module by LOC. Demonstrates the FPS-specific subset of the engine originally built for this project before SparkEngine generalized.

- **Source:** `GameModules/SparkGameFPS/Source/`
- **Notable:** `Game/Player.h` (~800 LOC), `Game/Game.h` (~660 LOC), weapon system, multiplayer integration.
- **Wires:** [Input](Input-System), [Camera](Camera-System), [Physics](Physics), [Networking](Networking), [Audio](Audio), [AI](AI-and-Navigation).

## SparkGameMMO

**Purpose:** MMO networking showcase built on the HeroEngine-inspired architecture.

- **Source:** `GameModules/SparkGameMMO/Source/`
- **Wires:** [Area Server Architecture](Area-Server-Architecture), [Dedicated Server](Dedicated-Server), [Persistence System](Persistence-System), weather, abilities, dialogue.

## SparkGameRPG

**Purpose:** classic RPG mechanics — quests, dialogue, party members, save/load.

- **Source:** `GameModules/SparkGameRPG/Source/`
- **Wires:** [Save System](Save-System), [Animation](Animation), [AI](AI-and-Navigation), [Cinematic Sequencer](Cinematic-Sequencer), [Dialogue System](Dialogue-System), [Gameplay Systems](Gameplay-Systems) (quests, abilities, conditions).

## SparkGameARPG

**Purpose:** Diablo-style click-to-move action RPG.

- **Source:** `GameModules/SparkGameARPG/Source/`
- **Notable:** `Combat/ARPGCombatSystem.h`, `Dungeon/ARPGDungeonSystem.h`, `Hero/ARPGHeroSystem.h`, `Loot/ARPGLootSystem.h`.
- **Wires:** [Loot and Crafting](Loot-And-Crafting-System), ability system, procedural dungeon generation.

## SparkGameOpenWorld

**Purpose:** large-world exploration — kilometer-scale terrain with streaming.

- **Source:** `GameModules/SparkGameOpenWorld/Source/`
- **Wires:** [Large World Support](Large-World-Support) (origin rebasing + seamless streaming), [Day/Night Cycle and Weather](Day-Night-Cycle-and-Weather), [Terrain and Procedural Generation](Terrain-and-Procedural-Generation), [HLOD and World Partition](HLOD-And-World-Partition).
- **Playable loop:** entering a point of interest records discovery; fast-travel POIs unlock immediately, and teleports/travel synchronize the active biome used by wildlife and dynamic events.

## SparkGamePlatformer

**Purpose:** 3D platformer — movement feel, jump mechanics, collectibles.

- **Source:** `GameModules/SparkGamePlatformer/Source/`
- **Wires:** [Audio](Audio), [Event System](Event-System), [Save System](Save-System), [Destruction System](Destruction-System).

## SparkGameRTS

**Purpose:** real-time strategy — unit selection, pathing, resource economy.

- **Source:** `GameModules/SparkGameRTS/Source/`
- **Wires:** [AI](AI-and-Navigation) (flocking + director), [Event System](Event-System), [Audio](Audio), weather, [Destruction System](Destruction-System).
- **Playable loop:** selection is backed by the live unit roster, while move/stop/hold commands and queued waypoints drive unit state and deterministic map-space movement.

## SparkGameRacing

**Purpose:** vehicle racing — wheeled/tracked/motorcycle vehicles from Jolt.

- **Source:** `GameModules/SparkGameRacing/Source/`
- **Wires:** [Physics](Physics) (vehicle subsystem), [Camera System](Camera-System) (chase/cockpit), [Audio](Audio), [Cinematic Sequencer](Cinematic-Sequencer).

## SparkGameVisualScript

**Purpose:** demonstrates the "zero C++" game module — all gameplay authored through [Visual Scripting](Visual-Scripting) graphs that compile to AngelScript at runtime.

- **Source:** `GameModules/SparkGameVisualScript/Source/`
- **Smallest module** at ~370 LOC because the C++ side only loads graph assets; logic lives in `.sgraph` files.

---

## Lifecycle — how the engine loads them

1. `EngineContext` queries each built module's `IModule::GetModuleInfo()` for metadata (name, dependencies, load order).
2. Modules load in dependency order; each `OnLoad(context)` call gets a stable service-locator pointer.
3. `OnUpdate(dt)` is ticked every frame between physics and render.
4. `OnUnload()` runs on engine shutdown or when [Hot Reload](Hot-Reload-Overview) rebuilds the DLL.

See [Creating a Game Module](Creating-a-Game-Module) for the full `IModule` contract.

## Related

- [Creating a Game Module](Creating-a-Game-Module) — build your own from the `EmptyProject` template.
- [Build System and CMake Modules](Build-System-and-CMake-Modules) — how game-module CMake targets are discovered.
- [Making Your First Game](Making-Your-First-Game) — step-by-step single-player tutorial.
- [Making Your First Multiplayer Game](Making-Your-First-Multiplayer-Game) — multiplayer walkthrough that uses SparkGameFPS.

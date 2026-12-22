# EndBullet

EndBullet is a game engine and editor written in plain C11 on [sokol](https://github.com/floooh/sokol). Games use raylib's API through a compatibility layer, so raylib itself isn't needed. Scripts are written in Lua 5.4, JavaScript, Python, C++ or Rust.

**Just want to try it?** Go to [[Installing]], then [[Getting Started]].

## Where to go

| I want to... | Read |
|---|---|
| Install the editor on Windows or Linux | [[Installing]] |
| Make my first project and play it | [[Getting Started]] |
| Learn the editor panels, terrain, lights, materials | [[Editor Guide]] |
| Write game scripts | [[Lua Scripting]] and [[Lua API Reference]]; also [[JavaScript Scripting|JavaScript-Scripting]], [[Python Scripting|Python-Scripting]], [[C++ Scripting|Cpp-Scripting]], [[Rust Scripting|Rust-Scripting]] |
| Script with nodes, or drive animation with a state machine | [[Visual Scripting|Visual-Scripting]], [[Animation Graphs|Animation-Graphs]] |
| Make menus, a HUD and text | [[Game UI]] |
| Make a 2D game: sprites, animation, tile maps, 2D physics | [[2D Games|2D]] |
| Make a game for several players | [[Multiplayer]] |
| Build gameplay: saves, items, dialogue, AI | [[Gameplay Systems]] |
| Build a tile-based game: grid levels, generated or hand-made rooms | [[Tile Grid]] |
| Scatter trees and grass, play sounds in 3D, animate characters | [[Scatter]], [[Audio]], [[Animation]] |
| Cut holes in terrain, add water and roads, flatten ground, stream a huge world | [[Terrain Holes and Surfaces]], [[Water, Roads and Flattening|Water-Roads-and-Flattening]], [[Terrain Streaming]], [[Post-Processing]] |
| Look up a key | [[Keyboard Shortcuts]] |
| Send my game to someone | [[Exporting Games]] |
| Build the editor from source | [[Building from Source]] |
| Make installers and releases | [[Packaging and Releases]] |
| Fix a problem | [[Troubleshooting]] and [[FAQ]] |
| Help with the code | [[Contributing]] |

## What's in the engine

- **Rendering**: `eb_render` on sokol_gfx, with OpenGL 4.3 or Direct3D 11 on Windows.
- **World**: an ECS with scenes, prefabs, heightmap terrain (holes, roads, water, streamed worlds far bigger than memory), instanced foliage scatter, voxel chunks with liquids, physics (shapes, queries, character controller, simple rigid bodies), frustum culling, lights, shadows, sky, particles, positional 3D audio and skeletal animation with crossfades, bone sockets and first-person arms.
- **Game UI**: Godot-style labels, buttons, panels and containers as scene entities, made in the editor's UI workspace.
- **Gameplay toolkit**: physics queries and triggers, levels and saves, random numbers, a game clock, events, stats, a content registry, a tile grid, inventory, dialogue, shops, pathfinding and AI.
- **Code**: scripts in Lua 5.4, JavaScript, Python, C++ or Rust with hot reload, bindings generated from `EB_SCRIPT` headers, reflection, a job system and networking.
- **Assets**: an asset database with stable GUIDs, model cooking, and export to a game program plus a `.pak` archive.
- **Editor**: dockable panels, undo and redo for everything, autosave and crash recovery, a built-in Lua code editor, and rebindable shortcuts.

## Links

- [Source code](https://github.com/Greddode/EndBullet) and [Releases](https://github.com/Greddode/EndBullet/releases)
- [Report a bug](https://github.com/Greddode/EndBullet/issues)
- Licence: [Mozilla Public License 2.0](https://github.com/Greddode/EndBullet/blob/main/LICENSE)

# Water, roads and flattening

## Water

Add a **Water** component to an entity (Inspector: Add component). The entity's height is the water's surface, and
the sheet is centred on it, `size` metres across (x, z). It is see-through and takes the scene's light. Overlapping
sheets are fine: a pond above a lake is the pond where they overlap.

```lua
local level = Water.LevelAt(x, z)          -- surface height, or -1000000000 when there is no water
if Water.Contains(vector3(x, y, z)) then ... end   -- the point is below the surface
local depth = Water.Depth(pos)             -- metres below the surface, 0 when dry
```

The sheet has no bottom: it ends where the ground hides it. Swimming, wading and splashes are the game's to decide with
these questions. Waves and flowing water are not in yet (the surface is calm).

## Flat ground: the Level brush

**Terrain tool, Level**: a flat circle (for anything that needs level ground: buildings, camps, arenas, runways) at the height of the ground where you started the stroke. Inside the brush's
inner part the ground is exactly flat; the edge blends back into the land by **Falloff** (0 = a cliff edge, 1 = a long
slope). One stroke is one undo step. To level at another height, use Flatten (Ctrl+click picks its height).

## Roads and paths: the Road tool

**Terrain tool, Road**: click points along where the road should go, then press **Enter** (or Lay road).

- **Width**: metres of road surface.
- **Shoulder**: metres each side where the ground blends into the road, so it doesn't leave a trench or a ridge.
- **Level the ground**: shapes the ground to the line between the points (their heights are where you clicked), or
  only paints when off.
- The painted layer is the one chosen below.

Backspace drops the last point, Esc clears them. Corners are straight lines, so use more points for curves. Laying a
road is one undo step. In C: `Terrain_ApplyRoad(terrain, points, count, &road)`.
